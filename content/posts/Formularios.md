---
typora-copy-images-to: ../../assets/
typora-root-url: ../../../
layout: post
slug: formularios-y-api
conToc: true
title : Formularios, validación y API REST
date: 2026-12-03T19:50:07+01:00
---

En este capítulo vamos a completar el CRUD de contactos: crear, editar y borrar desde formularios HTML. Después crearemos una API REST que reutilizará el mismo servicio.

## 3.1 Validación

Express no tiene un componente de formularios como Symfony, así que la validación la haremos nosotros. La regla de oro es: **nunca hay que fiarse de lo que envía el usuario**. Aunque el formulario HTML tenga `required` o `type="email"`, cualquiera puede enviar una petición con los datos que quiera.

Creamos `src/contacts/contacts.validation.js`:

```js
import { HttpError } from '../errors.js';

const ALLOWED = ['name', 'email'];
const EMAIL_RE = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

// partial = true para PATCH (todos los campos opcionales)
export function validateContact(body, { partial = false } = {}) {
  if (typeof body !== 'object' || body === null || Array.isArray(body)) {
    throw new HttpError(400, 'Body must be a JSON object');
  }

  const errors = [];

  for (const key of Object.keys(body)) {
    if (!ALLOWED.includes(key)) errors.push(`property ${key} should not exist`);
  }

  if (!partial || body.name !== undefined) {
    if (typeof body.name !== 'string' || body.name.trim() === '') errors.push('name should not be empty');
    else if (body.name.length > 100) errors.push('name must be at most 100 characters');
  }

  if (!partial || body.email !== undefined) {
    if (typeof body.email !== 'string' || !EMAIL_RE.test(body.email)) errors.push('email must be an email');
  }

  if (errors.length) throw new HttpError(400, errors);

  // Devolvemos solo los campos permitidos (equivale a "whitelist")
  return Object.fromEntries(ALLOWED.filter((k) => body[k] !== undefined).map((k) => [k, body[k]]));
}

export function parseId(raw) {
  const id = Number(raw);
  if (!Number.isInteger(id) || id < 1) throw new HttpError(400, 'Validation failed (numeric id is expected)');
  return id;
}
```

`validateContact` recibe el cuerpo de la petición (`req.body`) y:

1. Comprueba que sea un objeto.
2. Rechaza cualquier campo que no esté en la lista `ALLOWED`. Así nadie puede colarnos, por ejemplo, un `id`.
3. Comprueba cada campo y va acumulando los errores en un array.
4. Si hay errores lanza un `HttpError` 400 (*Bad Request*) con **todos** ellos, para poder mostrarlos de una vez en el formulario.
5. Si todo es correcto, devuelve un objeto nuevo solo con los campos permitidos.

El parámetro `partial` lo usaremos en la API: cuando se modifica un contacto con `PATCH` solo se envían los campos que cambian, así que ninguno es obligatorio.

`parseId` convierte el `id` de la URL (que siempre llega como texto) en un número entero positivo, o lanza un 400 si no lo es. Por ejemplo, `/contacts/abc/edit` dará un error 400.

## 3.2 La vista del formulario

Usaremos la misma vista para crear y para editar. Creamos `src/views/contacts/form.ejs`:

```html
<%- include('../partials/header') %>

<h1><%= title %></h1>

<% if (errors.length) { %>
  <div class="alert alert-error">
    <ul>
      <% errors.forEach((e) => { %><li><%= e %></li><% }) %>
    </ul>
  </div>
<% } %>

<form action="<%= action %>" method="post" class="form" novalidate>
  <label>
    Nombre
    <input type="text" name="name" value="<%= contact.name ?? '' %>" maxlength="100" required autofocus>
  </label>
  <label>
    Email
    <input type="email" name="email" value="<%= contact.email ?? '' %>" required>
  </label>
  <div class="form-actions">
    <button type="submit" class="btn btn-primary">Guardar</button>
    <a href="/contacts" class="btn">Cancelar</a>
  </div>
</form>

<%- include('../partials/footer') %>
```

La vista recibe cuatro variables:

* `title`: el título (*Nuevo contacto* o *Editar contacto*).
* `contact`: los valores con los que rellenar los campos. Al crear será un objeto vacío.
* `action`: la URL a la que se envía el formulario.
* `errors`: la lista de errores de validación.

> -info-**novalidate**
>
> El atributo `novalidate` desactiva la validación del navegador. Lo ponemos para poder comprobar que la validación del servidor funciona. Cuando acabes las pruebas puedes quitarlo, pero recuerda que la validación del servidor tiene que seguir estando.

## 3.3 Crear un contacto

Reescribimos `src/contacts/contacts.web.js` con las rutas para crear:

```js
import { Router } from 'express';
import { HttpError } from '../errors.js';
import * as service from './contacts.service.js';
import { parseId, validateContact } from './contacts.validation.js';

const router = Router();

const MESSAGES = {
  created: 'Contacto creado.',
  updated: 'Contacto actualizado.',
  deleted: 'Contacto eliminado.',
};

function renderFormOnError(res, err, view) {
  if (err instanceof HttpError && (err.status === 400 || err.status === 409)) {
    return res.status(err.status).render('contacts/form', {
      ...view,
      errors: err.details ?? [err.message],
    });
  }
  throw err;
}

router.get('/', async (req, res) => {
  res.render('contacts/index', {
    title: 'Contactos',
    contacts: await service.findAll(),
    message: MESSAGES[req.query.msg],
  });
});

router.get('/new', (req, res) => {
  res.render('contacts/form', { title: 'Nuevo contacto', contact: {}, action: '/contacts', errors: [] });
});

router.post('/', async (req, res) => {
  try {
    await service.create(validateContact(req.body));
    res.redirect('/contacts?msg=created');
  } catch (err) {
    renderFormOnError(res, err, { title: 'Nuevo contacto', contact: req.body, action: '/contacts' });
  }
});

export default router;
```

El flujo es el siguiente:

1. `GET /contacts/new` muestra el formulario vacío.
2. El usuario lo envía y llega un `POST /contacts`. Los datos están en `req.body` gracias a `express.urlencoded()`.
3. Validamos y, si todo va bien, creamos el contacto y **redirigimos** al listado.
4. Si hay un error de validación (400) o el email está repetido (409), `renderFormOnError` vuelve a pintar el formulario con los datos que había escrito el usuario y la lista de errores. Cualquier otro error se relanza para que lo gestione `errorHandler`.

> -info-**Post/Redirect/Get**
>
> Después de un `POST` correcto **siempre** se redirige, nunca se pinta la página directamente. Si no lo hiciéramos, al recargar la página el navegador volvería a enviar el formulario y crearíamos el contacto dos veces. En Symfony es lo que hace `return $this->redirectToRoute(...)`.

Para mostrar el mensaje de *Contacto creado* usamos un truco sencillo: redirigimos a `/contacts?msg=created`. En el listado leemos `req.query.msg` y buscamos el texto en el objeto `MESSAGES`. Si alguien escribe a mano `?msg=loquesea`, `MESSAGES['loquesea']` es `undefined` y no se muestra nada. (En Symfony usaríamos los *flash messages*, que necesitan sesión).

> -hint-**El orden de las rutas importa**
>
> La ruta `/new` debe definirse **antes** que cualquier ruta con parámetro como `/:id`. Si no, Express pensaría que `new` es un `id`.

Comprueba que funciona: crea un contacto, intenta crear uno con el nombre vacío, con un email incorrecto y con un email repetido.

## 3.4 Editar un contacto

Añadimos al router las rutas para editar:

```js
router.get('/:id/edit', async (req, res) => {
  const contact = await service.findOne(parseId(req.params.id));
  res.render('contacts/form', {
    title: 'Editar contacto', contact, action: `/contacts/${contact.id}/edit`, errors: [],
  });
});

// Los formularios HTML solo admiten GET y POST, así que no usamos PATCH aquí
router.post('/:id/edit', async (req, res) => {
  const id = parseId(req.params.id);
  try {
    await service.update(id, validateContact(req.body));
    res.redirect('/contacts?msg=updated');
  } catch (err) {
    renderFormOnError(res, err, {
      title: 'Editar contacto', contact: { id, ...req.body }, action: `/contacts/${id}/edit`,
    });
  }
});
```

`:id` es un **parámetro de ruta**: con la URL `/contacts/5/edit`, `req.params.id` vale `"5"`.

En el `GET` cargamos el contacto y lo pasamos al formulario para que aparezca relleno. Si el contacto no existe, `service.findOne` lanza un 404 y, como estamos en Express 5, el error llega solo a `errorHandler`.

> -info-**Express 5 y los errores en funciones async**
>
> En Express 4, si una función `async` lanzaba un error, la petición se quedaba colgada y había que capturarlo con `try/catch` y llamar a `next(err)`. **Express 5** captura automáticamente los errores de las funciones `async` y los pasa al middleware de errores. Por eso en la mayoría de rutas no ponemos `try/catch`: solo lo hacemos cuando queremos tratar el error de una forma especial (como volver a pintar el formulario).

Prueba a editar `http://localhost:3000/contacts/999/edit` y `http://localhost:3000/contacts/abc/edit`: deben aparecer las páginas de error 404 y 400.

## 3.5 Borrar un contacto

Por último, la ruta para borrar:

```js
router.post('/:id/delete', async (req, res) => {
  await service.remove(parseId(req.params.id));
  res.redirect('/contacts?msg=deleted');
});
```

En el listado el botón *Eliminar* está dentro de un pequeño formulario con `method="post"` y un `confirm()` de JavaScript para pedir confirmación.

> -warning-**Nunca borrar con GET**
>
> Una acción que modifica datos nunca debe hacerse con un enlace (`GET`). Los navegadores, los buscadores y algunas extensiones siguen enlaces automáticamente para precargar páginas, y podrían borrar datos sin que nadie haya pulsado nada. Por eso borramos con `POST`.

Ya tenemos el CRUD completo de contactos. Haz commit:

```bash
git add .
git commit -m "CRUD de contactos con formularios"
```

## 3.6 API REST

Además de la web, vamos a ofrecer una **API REST** que devuelva JSON, por ejemplo para una aplicación móvil o un *frontend* en React. Gracias a que toda la lógica está en el servicio y en la validación, la API es muy corta.

Creamos `src/contacts/contacts.api.js`:

```js
import { Router } from 'express';
import * as service from './contacts.service.js';
import { parseId, validateContact } from './contacts.validation.js';

const router = Router();

// Express 5 captura los errores de las funciones async y los pasa al errorHandler

router.get('/', async (req, res) => {
  res.json(await service.findAll());
});

router.get('/:id', async (req, res) => {
  res.json(await service.findOne(parseId(req.params.id)));
});

router.post('/', async (req, res) => {
  const data = validateContact(req.body);
  res.status(201).json(await service.create(data));
});

router.patch('/:id', async (req, res) => {
  const id = parseId(req.params.id);
  const data = validateContact(req.body, { partial: true });
  res.json(await service.update(id, data));
});

router.delete('/:id', async (req, res) => {
  await service.remove(parseId(req.params.id));
  res.status(204).end();
});

export default router;
```

Las rutas siguen las convenciones REST:

| Método | URL | Acción | Respuesta |
|---|---|---|---|
| `GET` | `/api/contacts` | Listar | 200 + array |
| `GET` | `/api/contacts/:id` | Ver uno | 200 o 404 |
| `POST` | `/api/contacts` | Crear | 201 + contacto creado |
| `PATCH` | `/api/contacts/:id` | Modificar algunos campos | 200 + contacto modificado |
| `DELETE` | `/api/contacts/:id` | Borrar | 204 (sin cuerpo) |

Y la montamos en `src/app.js`, debajo de la ruta web:

```js
import contactsApi from './contacts/contacts.api.js';
// ...
app.use('/api/contacts', contactsApi);
app.use('/contacts', contactsWeb);
```

Como la URL empieza por `/api/`, el `errorHandler` que hicimos en el primer capítulo responderá con JSON en lugar de con una página HTML.

## 3.7 Probar la API

Para probar la API podemos usar `curl` desde la terminal (o Postman, o la extensión *REST Client* de VS Code).

Listar:

```bash
curl http://localhost:3000/api/contacts
```

Crear:

```bash
curl -i -X POST http://localhost:3000/api/contacts \
  -H "Content-Type: application/json" \
  -d '{"name": "Pepe", "email": "pepe@example.com"}'
```

La opción `-i` muestra las cabeceras de la respuesta: debe aparecer `HTTP/1.1 201 Created`.

Modificar solo el nombre:

```bash
curl -X PATCH http://localhost:3000/api/contacts/1 \
  -H "Content-Type: application/json" \
  -d '{"name": "Ana María"}'
```

Enviar datos incorrectos:

```bash
curl -X POST http://localhost:3000/api/contacts \
  -H "Content-Type: application/json" \
  -d '{"name": "", "email": "nada", "id": 7}'
```

Debe responder con un 400 y todos los errores:

```json
{"statusCode":400,"message":["property id should not exist","name should not be empty","email must be an email"]}
```

Borrar:

```bash
curl -i -X DELETE http://localhost:3000/api/contacts/1
```

> -hint-**Content-Type**
>
> Si te olvidas de la cabecera `Content-Type: application/json`, `express.json()` no leerá el cuerpo y `req.body` estará vacío, así que la validación fallará. Revisa bien la cabecera si te da errores que no esperas.

Haz commit:

```bash
git add .
git commit -m "API REST de contactos"
```

**Resumiendo:**

* La validación se hace siempre en el servidor y devuelve solo los campos permitidos.
* Tras un `POST` correcto se redirige (Post/Redirect/Get); si hay errores se vuelve a pintar el formulario.
* Las operaciones que modifican datos se hacen con `POST`, nunca con enlaces.
* La web y la API comparten el mismo servicio y la misma validación; solo cambia la forma de responder (`render` o `json`).
