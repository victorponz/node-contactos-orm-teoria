---
typora-copy-images-to: ../../assets/
typora-root-url: ../../../
layout: post
slug: primeros-pasos
conToc: true
title : Primeros pasos
date: 2026-12-05T19:50:07+01:00
---

En este tutorial vamos a construir, desde cero, una agenda de contactos con **Node.js**. Usaremos:

* **Express 5**: el framework web (el equivalente a los controladores y el enrutador de Symfony).
* **EJS**: el motor de plantillas (el equivalente a Twig).
* **TypeORM** con **SQLite**: el ORM (el equivalente a Doctrine).
* **express-session** y **bcryptjs**: para el registro, login y logout de usuarios.

Al acabar tendremos una aplicación con contactos, provincias y países, con relaciones entre ellos, una API REST y control de acceso.

## 1.1 Requisitos

Necesitamos tener instalado **Node.js 20.11 o superior**. Comprueba la versión con:

```bash
node --version
npm --version
```

> -warning-**Versión de Node**
>
> Usaremos `import.meta.dirname`, que solo existe a partir de Node 20.11. Si tienes una versión anterior la aplicación fallará al arrancar.

También es recomendable instalar el cliente de línea de comandos de SQLite para poder ver la base de datos:

```bash
sudo apt install sqlite3
```

## 1.2 Crear el proyecto

Creamos la carpeta del proyecto e inicializamos `npm`:

```bash
mkdir node-contactos-orm
cd node-contactos-orm
npm init -y
git init
```

El comando `npm init -y` crea el archivo `package.json`, que es el equivalente al `composer.json` de PHP: describe el proyecto, sus dependencias y sus scripts.

Ahora instalamos las dos primeras dependencias, Express y EJS:

```bash
npm install express ejs
```

Se habrá creado la carpeta `node_modules` (el equivalente a `vendor`) y el archivo `package-lock.json`. La carpeta `node_modules` **nunca** se sube al repositorio, así que creamos el archivo `.gitignore`:

```
/node_modules
```

Abre `package.json` y déjalo así:

```json
{
  "name": "contacts-orm",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "start": "node src/server.js",
    "dev": "node --watch src/server.js"
  },
  "dependencies": {
    "ejs": "^3.1.10",
    "express": "^5.1.0"
  }
}
```

Fíjate en dos cosas:

* `"type": "module"` indica que vamos a usar **módulos ES** (`import` / `export`) en lugar de los antiguos `require` / `module.exports`.
* En `scripts` definimos dos comandos: `npm start` arranca el servidor y `npm run dev` lo arranca en modo *watch*, es decir, se reinicia solo cada vez que guardamos un archivo.

> -info-**npm install**
>
> Cuando te descargues el proyecto de GitHub en otro ordenador, lo primero que tienes que hacer es ejecutar `npm install`, que lee `package.json` e instala todas las dependencias en `node_modules`.

## 1.3 Estructura del proyecto

Todo el código irá dentro de la carpeta `src`. Al final del tutorial la estructura será esta:

```
src/
  server.js          inicializa la base de datos y arranca el servidor
  app.js             Express: vistas, sesiones, middlewares, routers
  data-source.js     configuración de TypeORM
  errors.js          clase HttpError y middlewares de error
  entities/          Contact, Provincia, Pais, User
  contacts/          servicio, validación, rutas web y rutas de la API
  provincias/        servicio, validación, rutas web y rutas de la API
  paises/            servicio, validación, rutas web y rutas de la API
  auth/              servicio, validación, middlewares y rutas de login/registro
  views/             plantillas EJS
  public/            archivos estáticos (styles.css)
```

Cada carpeta de funcionalidad (`contacts`, `provincias`...) tiene los mismos archivos:

| Archivo | Para qué sirve | En Symfony sería... |
|---|---|---|
| `xxx.service.js` | Acceso a datos con el repositorio del ORM | El repositorio / un servicio |
| `xxx.validation.js` | Comprobar los datos que llegan del usuario | Las restricciones del formulario |
| `xxx.web.js` | Rutas que devuelven HTML | Un controlador con `render` |
| `xxx.api.js` | Rutas que devuelven JSON | Un controlador con `json` |

Crea las carpetas:

```bash
mkdir -p src/views/partials src/views/contacts src/public src/contacts
```

## 1.4 El servidor

El punto de entrada de la aplicación es `src/server.js`. De momento solo importa la aplicación y la pone a escuchar en un puerto:

```js
import app from './app.js';

const port = process.env.PORT ?? 3000;

app.listen(port, () => console.log(`Servidor escuchando en http://localhost:${port}`));
```

`process.env.PORT` lee la variable de entorno `PORT`. Si no existe, el operador `??` hace que se use el puerto `3000`.

> -info-**¿Por qué separar server.js y app.js?**
>
> En `app.js` configuramos Express (vistas, rutas, middlewares) y en `server.js` lo arrancamos. Así, más adelante, podremos inicializar la base de datos en `server.js` antes de levantar el servidor, y también podríamos importar `app.js` desde los tests sin abrir ningún puerto.

## 1.5 La aplicación Express

Creamos el archivo `src/app.js`:

```js
import express from 'express';
import path from 'node:path';
import contactsWeb from './contacts/contacts.web.js';
import { errorHandler, notFound } from './errors.js';

const app = express();
const dirname = import.meta.dirname;

app.set('view engine', 'ejs');
app.set('views', path.join(dirname, 'views'));

app.use(express.static(path.join(dirname, 'public')));
app.use(express.json());
app.use(express.urlencoded({ extended: false }));

app.get('/', (req, res) => res.redirect('/contacts'));
app.use('/contacts', contactsWeb);

app.use(notFound);
app.use(errorHandler);

export default app;
```

Vamos a verlo línea a línea:

* `app.set('view engine', 'ejs')` indica que las plantillas son EJS, y `app.set('views', ...)` en qué carpeta están.
* `express.static` sirve los archivos de la carpeta `public` tal cual. Así, `src/public/styles.css` estará disponible en `http://localhost:3000/styles.css`.
* `express.json()` lee el cuerpo de las peticiones con JSON (lo usará la API) y lo deja en `req.body`.
* `express.urlencoded()` hace lo mismo con los datos de los formularios HTML.
* `app.get('/', ...)` define una ruta: cuando alguien entre en `/` lo redirigimos a `/contacts`.
* `app.use('/contacts', contactsWeb)` monta un **router**: todas las rutas definidas en `contactsWeb` cuelgan de `/contacts`.
* `notFound` y `errorHandler` se ejecutan si ninguna ruta anterior ha respondido o si se ha producido un error. Los veremos enseguida.

> -info-**Middlewares**
>
> En Express casi todo es un *middleware*: una función `(req, res, next)` que recibe la petición, puede hacer algo con ella (leer el cuerpo, comprobar si hay sesión...) y o bien responde, o bien llama a `next()` para pasarle el turno al siguiente. Se ejecutan **en el orden** en que se registran con `app.use`, por eso el orden de las líneas de `app.js` es importante.

## 1.6 Gestión de errores

Cuando algo vaya mal (un contacto que no existe, datos incorrectos...) lanzaremos un error con su código HTTP. Para ello creamos la clase `HttpError` en `src/errors.js`:

```js
export class HttpError extends Error {
  constructor(status, message) {
    super(Array.isArray(message) ? message.join(', ') : message);
    this.status = status;
    this.details = Array.isArray(message) ? message : undefined;
  }
}

const isApi = (req) => req.originalUrl.startsWith('/api/');

export function notFound(req, res, next) {
  next(new HttpError(404, `Cannot ${req.method} ${req.path}`));
}

// Middleware de errores: responde JSON en /api y una página HTML en el resto
export function errorHandler(err, req, res, next) {
  const status = err.status ?? 500;
  if (status === 500) console.error(err);
  const message = err.details ?? (status === 500 ? 'Internal server error' : err.message);

  res.status(status);
  if (isApi(req)) return res.json({ statusCode: status, message });
  res.render('error', { title: `Error ${status}`, status, message });
}
```

* `HttpError` admite un mensaje o un array de mensajes (por ejemplo, todos los errores de validación de un formulario). En ese caso los guarda en `details`.
* `notFound` se ejecuta cuando ninguna ruta ha respondido y genera un error 404.
* `errorHandler` es un **middleware de errores**: Express lo reconoce porque tiene **cuatro** parámetros. Si la URL empieza por `/api/` responde con JSON; en otro caso pinta la plantilla `error`.

> -warning-**Errores 500**
>
> Fíjate en que si el error es inesperado (500) no se muestra el mensaje real al usuario sino `Internal server error`. El error completo solo se escribe en la consola del servidor. Nunca hay que enseñar al usuario los detalles internos de un fallo.

## 1.7 Plantillas EJS

EJS es HTML con etiquetas especiales para meter JavaScript:

| Etiqueta | Qué hace | En Twig sería... |
|---|---|---|
| `<%= valor %>` | Imprime el valor **escapando** el HTML | `{{ valor }}` |
| `<%- valor %>` | Imprime el valor **sin escapar** | `{{ valor\|raw }}` |
| `<% codigo %>` | Ejecuta código JavaScript (if, bucles...) | `{% ... %}` |
| `<%- include('x') %>` | Incluye otra plantilla | `{{ include('x') }}` |

> -warning-**Escapar siempre**
>
> Usa siempre `<%= %>` para imprimir datos que vengan del usuario. Si usaras `<%- %>` y alguien guardara como nombre `<script>...</script>`, ese código se ejecutaría en el navegador de quien viera el listado (un ataque XSS). `<%- %>` solo se usa para `include`.

EJS no tiene herencia de plantillas como Twig (`extends` y `block`), así que lo que haremos será partir la página en una cabecera y un pie que incluiremos en todas las vistas.

Creamos `src/views/partials/header.ejs`:

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title><%= title %> · Agenda</title>
  <link rel="stylesheet" href="/styles.css">
</head>
<body>
  <header class="topbar">
    <a href="/contacts" class="brand">📇 Agenda</a>
    <nav class="nav">
      <a href="/contacts" class="btn">Contactos</a>
    </nav>
  </header>
  <main class="container">
```

Y `src/views/partials/footer.ejs`:

```html
  </main>
</body>
</html>
```

Todas las vistas recibirán una variable `title`, que se usa en la etiqueta `<title>`.

Ahora la plantilla de error, `src/views/error.ejs`:

```html
<%- include('partials/header') %>

<h1>Error <%= status %></h1>
<p class="alert alert-error"><%= Array.isArray(message) ? message.join(', ') : message %></p>
<p><a href="/contacts" class="btn">← Volver al listado</a></p>

<%- include('partials/footer') %>
```

## 1.8 La hoja de estilos

Como el objetivo del tutorial no es el CSS, copia directamente el siguiente archivo en `src/public/styles.css`:

```css
:root {
  --bg: #f5f6f8; --card: #fff; --text: #1f2933; --muted: #6b7280; --border: #e2e5ea;
  --primary: #2563eb; --danger: #dc2626; --ok-bg: #e7f6ec; --ok: #166534; --err-bg: #fdecec; --err: #991b1b;
}
* { box-sizing: border-box; }
body { margin: 0; font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
       background: var(--bg); color: var(--text); }
a { color: var(--primary); }

.topbar { background: var(--card); border-bottom: 1px solid var(--border); padding: .9rem 1.5rem; }
.brand { font-weight: 700; text-decoration: none; color: var(--text); }
.container { max-width: 760px; margin: 2rem auto; padding: 0 1rem; }
.page-head { display: flex; justify-content: space-between; align-items: center; gap: 1rem; }

.btn { display: inline-block; padding: .45rem .9rem; border: 1px solid var(--border); border-radius: 6px;
       background: var(--card); color: var(--text); text-decoration: none; font: inherit; cursor: pointer; }
.btn:hover { filter: brightness(.96); }
.btn-primary { background: var(--primary); border-color: var(--primary); color: #fff; }
.btn-danger { color: var(--danger); border-color: var(--danger); }

.table { width: 100%; border-collapse: collapse; background: var(--card);
         border: 1px solid var(--border); border-radius: 8px; overflow: hidden; }
.table th, .table td { padding: .7rem .9rem; text-align: left; border-bottom: 1px solid var(--border); }
.table th { background: #fafbfc; font-size: .85rem; color: var(--muted); text-transform: uppercase; }
.table tr:last-child td { border-bottom: none; }
.actions { display: flex; gap: .5rem; justify-content: flex-end; }
.actions form { margin: 0; }

.form { display: grid; gap: 1rem; background: var(--card); padding: 1.5rem;
        border: 1px solid var(--border); border-radius: 8px; }
.form label { display: grid; gap: .35rem; font-weight: 600; }
.form input, .form select { padding: .55rem .7rem; border: 1px solid var(--border); border-radius: 6px; font: inherit; }
.form input:focus, .form select:focus { outline: 2px solid var(--primary); outline-offset: -1px; }
.form-actions { display: flex; gap: .5rem; }

.alert { padding: .75rem 1rem; border-radius: 6px; }
.alert ul { margin: 0; padding-left: 1.2rem; }
.alert-success { background: var(--ok-bg); color: var(--ok); }
.alert-error { background: var(--err-bg); color: var(--err); }
.empty { color: var(--muted); }

@media (max-width: 560px) {
  .table thead { display: none; }
  .table td { display: block; border: none; padding: .3rem .9rem; }
  .table tr { display: block; border-bottom: 1px solid var(--border); padding: .5rem 0; }
  .actions { justify-content: flex-start; }
}

/* Autenticación */
.topbar { display: flex; justify-content: space-between; align-items: center; gap: 1rem; }
.nav { display: flex; align-items: center; gap: .6rem; }
.nav form { margin: 0; }
.muted { color: var(--muted); }
.auth { max-width: 400px; margin: 0 auto; }
.auth .form { margin: 1rem 0; }
```

## 1.9 El primer router: listado de contactos

Todavía no tenemos base de datos, así que vamos a empezar con un array de contactos de prueba, igual que se suele hacer en Symfony antes de configurar Doctrine.

Creamos `src/contacts/contacts.web.js`:

```js
import { Router } from 'express';

const router = Router();

// Datos de prueba: en el siguiente capítulo los leeremos de la base de datos
const contacts = [
  { id: 1, name: 'Ana', email: 'ana@example.com' },
  { id: 2, name: 'Luis', email: 'luis@example.com' },
  { id: 3, name: 'Marta', email: 'marta@example.com' },
];

router.get('/', (req, res) => {
  res.render('contacts/index', {
    title: 'Contactos',
    contacts,
    message: undefined,
  });
});

export default router;
```

Un `Router` es un mini-Express en el que definimos rutas. Como lo hemos montado en `/contacts`, la ruta `'/'` de este router corresponde a la URL `/contacts`.

`res.render('contacts/index', {...})` pinta la plantilla `src/views/contacts/index.ejs` pasándole las variables indicadas. Es el equivalente a `$this->render('contacts/index.html.twig', [...])` de Symfony.

> -info-**req y res**
>
> Cada ruta recibe dos objetos: `req` (*request*), con todo lo que envía el navegador (`req.params`, `req.query`, `req.body`...), y `res` (*response*), con los métodos para responder: `res.render()` para HTML, `res.json()` para JSON, `res.redirect()` para redirigir y `res.status()` para cambiar el código HTTP.

Ahora creamos la vista `src/views/contacts/index.ejs`:

```html
<%- include('../partials/header') %>

<div class="page-head">
  <h1>Contactos</h1>
  <a href="/contacts/new" class="btn btn-primary">+ Nuevo contacto</a>
</div>

<% if (message) { %>
  <p class="alert alert-success"><%= message %></p>
<% } %>

<% if (contacts.length === 0) { %>
  <p class="empty">Todavía no hay contactos.</p>
<% } else { %>
  <table class="table">
    <thead>
      <tr><th>ID</th><th>Nombre</th><th>Email</th><th></th></tr>
    </thead>
    <tbody>
      <% contacts.forEach((c) => { %>
        <tr>
          <td><%= c.id %></td>
          <td><%= c.name %></td>
          <td><a href="mailto:<%= c.email %>"><%= c.email %></a></td>
          <td class="actions">
            <a href="/contacts/<%= c.id %>/edit" class="btn">Editar</a>
            <form action="/contacts/<%= c.id %>/delete" method="post"
                  onsubmit="return confirm('¿Eliminar a <%= c.name.replace(/'/g, '') %>?')">
              <button type="submit" class="btn btn-danger">Eliminar</button>
            </form>
          </td>
        </tr>
      <% }) %>
    </tbody>
  </table>
<% } %>

<%- include('../partials/footer') %>
```

Observa cómo se escriben los `if` y los bucles: el código JavaScript va dentro de `<% %>` y las llaves `{ }` abren y cierran bloques que pueden contener HTML.

Los botones *Editar*, *Eliminar* y *Nuevo contacto* todavía no funcionan: los programaremos en el capítulo de formularios.

## 1.10 Arrancar la aplicación

Ejecuta:

```bash
npm run dev
```

Y abre `http://localhost:3000`. Te debe redirigir a `http://localhost:3000/contacts` y mostrar la tabla con los tres contactos de prueba.

Prueba también una URL que no exista, por ejemplo `http://localhost:3000/hola`. Debe aparecer la página de *Error 404* que pinta `errorHandler`.

> -hint-**Modo watch**
>
> Como hemos arrancado con `npm run dev`, cada vez que guardes un archivo el servidor se reinicia solo. Si en algún momento ves en la consola un error y el servidor se queda parado, corrígelo y guarda: se volverá a levantar.

Haz un commit con el trabajo realizado:

```bash
git add .
git commit -m "Primeros pasos: Express y EJS"
```

**Resumiendo:**

* `server.js` arranca el servidor y `app.js` configura Express.
* Las rutas se agrupan en *routers* que se montan con `app.use('/prefijo', router)`.
* Las vistas se pintan con `res.render('vista', variables)` y usan `<%= %>` para imprimir datos.
* Los errores se lanzan como `HttpError` y los gestiona un único middleware de errores.
