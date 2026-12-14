---
typora-copy-images-to: ../../assets/
typora-root-url: ../../../
layout: post
slug: relaciones-entre-entidades
conToc: true
title : Relaciones entre entidades
date: 2026-12-02T19:50:07+01:00
---

Vamos a añadir a la aplicación provincias y países:

* Una **provincia** tiene muchos contactos, y cada contacto pertenece (opcionalmente) a una provincia.
* Un **país** tiene muchas provincias, y cada provincia pertenece (opcionalmente) a un país.

Las dos son relaciones **1:N** (uno a muchos).

```
pais 1 ──── N provincia 1 ──── N contact
```

## 4.1 Relaciones 1:N en TypeORM

En la base de datos, una relación 1:N se guarda con una **clave ajena** en la tabla del lado "N". Es decir, la tabla `contact` tendrá una columna `provincia_id`.

En TypeORM, igual que en Doctrine, la relación se define en las dos entidades:

| Lado | Entidad | Tipo de relación | Propiedad | Doctrine |
|---|---|---|---|---|
| N | `Contact` | `many-to-one` | `contact.provincia` (una `Provincia`) | `#[ORM\ManyToOne]` |
| 1 | `Provincia` | `one-to-many` | `provincia.contactos` (array de `Contact`) | `#[ORM\OneToMany]` |

El lado `many-to-one` es el **propietario** de la relación: es el que crea la columna `provincia_id`. El lado `one-to-many` es la **inversa**: no crea ninguna columna, solo nos permite navegar de la provincia a sus contactos.

## 4.2 La entidad Provincia

Creamos `src/entities/Provincia.js`:

```js
import { EntitySchema } from 'typeorm';

export class Provincia {
  constructor(nombre) {
    this.nombre = nombre;
  }
}

// Lado "1" de la relación 1:N: una provincia tiene muchos contactos.
// La clave ajena (provincia_id) vive en la tabla contact, no aquí;
// por eso esta relación es solo la inversa de la que define Contact.
export const ProvinciaSchema = new EntitySchema({
  name: 'Provincia',
  target: Provincia,
  tableName: 'provincia',
  columns: {
    id:     { type: 'integer', primary: true, generated: true },
    nombre: { type: 'varchar', length: 100, unique: true },
  },
  relations: {
    contactos: {
      type: 'one-to-many',
      target: 'Contact',
      inverseSide: 'provincia', // propiedad de Contact que apunta aquí
    },
  },
});
```

Las relaciones se definen en `relations`. `target` es el **nombre** de la otra entidad (el `name` de su `EntitySchema`) e `inverseSide` es el nombre de la propiedad que hay en la otra entidad.

> -info-**¿Por qué target es un texto?**
>
> `Contact.js` necesitará importar `Provincia` y `Provincia.js` necesitaría importar `Contact`. Eso es una **dependencia circular**, que con módulos ES puede dar errores. Al usar el nombre como texto (`'Contact'`) evitamos tener que importar la otra clase.

## 4.3 Añadir la relación a Contact

Ahora añadimos el lado propietario en `src/entities/Contact.js`. Solo cambia el `EntitySchema`, al que añadimos `relations`:

```js
export const ContactSchema = new EntitySchema({
  name: 'Contact',
  target: Contact,
  tableName: 'contact',
  columns: {
    id:    { type: 'integer', primary: true, generated: true },
    name:  { type: 'varchar', length: 100 },
    email: { type: 'varchar', unique: true },
  },
  relations: {
    // Lado "N" de la relación: muchos contactos pertenecen a una provincia.
    // Crea la columna provincia_id (clave ajena) en la tabla contact.
    provincia: {
      type: 'many-to-one',
      target: 'Provincia',
      inverseSide: 'contactos',
      joinColumn: { name: 'provincia_id' },
      nullable: true,        // un contacto puede no tener provincia
      onDelete: 'RESTRICT',  // no se puede borrar una provincia con contactos
    },
  },
});
```

* `joinColumn` indica el nombre de la columna de la clave ajena.
* `nullable: true` permite que un contacto no tenga provincia. Si fuera `false`, todos los contactos que ya tenemos darían error porque no tienen provincia.
* `onDelete: 'RESTRICT'` hace que la base de datos impida borrar una provincia que tenga contactos.

Por último, registramos la nueva entidad en `src/data-source.js`:

```js
import { ContactSchema } from './entities/Contact.js';
import { ProvinciaSchema } from './entities/Provincia.js';

export const AppDataSource = new DataSource({
  // ...
  entities: [ContactSchema, ProvinciaSchema],
  // ...
});
```

Reinicia la aplicación y comprueba con `sqlite3` que se ha creado la tabla `provincia` y que la tabla `contact` tiene la columna `provincia_id`:

```bash
sqlite3 contacts.sqlite ".schema"
```

## 4.4 El servicio de provincias

Creamos la carpeta `src/provincias` y dentro `provincias.service.js`:

```js
import { AppDataSource, isUniqueViolation } from '../data-source.js';
import { Contact } from '../entities/Contact.js';
import { Provincia } from '../entities/Provincia.js';
import { HttpError } from '../errors.js';

const repo = () => AppDataSource.getRepository(Provincia);

async function save(provincia) {
  try {
    return await repo().save(provincia);
  } catch (e) {
    if (isUniqueViolation(e)) throw new HttpError(409, 'Provincia already exists');
    throw e;
  }
}

// Con QueryBuilder añadimos a cada provincia el número de contactos (numContactos)
// sin tener que cargar todos los contactos:
//   SELECT p.id, p.nombre, COUNT(c.id) AS numContactos
//   FROM provincia p LEFT JOIN contact c ON c.provincia_id = p.id
//   GROUP BY p.id ORDER BY p.nombre
export async function findAll() {
  const rows = await repo()
    .createQueryBuilder('p')
    .leftJoin('p.contactos', 'c')
    .select('p.id', 'id')
    .addSelect('p.nombre', 'nombre')
    .addSelect('COUNT(c.id)', 'numContactos')
    .groupBy('p.id')
    .orderBy('p.nombre', 'ASC')
    .getRawMany(); // filas planas, no entidades
  return rows.map((r) => ({ ...r, numContactos: Number(r.numContactos) }));
}

// relations: carga también los contactos de la provincia (JOIN)
export async function findOne(id, { withContactos = false } = {}) {
  const provincia = await repo().findOne({
    where: { id },
    relations: withContactos ? { contactos: true } : {},
  });
  if (!provincia) throw new HttpError(404, `Provincia ${id} not found`);
  return provincia;
}

export function create({ nombre }) {
  return save(new Provincia(nombre));
}

export async function update(id, data) {
  const provincia = await findOne(id);
  Object.assign(provincia, data);
  return save(provincia);
}

export async function remove(id) {
  const provincia = await findOne(id);
  const count = await AppDataSource.getRepository(Contact).countBy({ provincia: { id } });
  if (count > 0) throw new HttpError(409, `Provincia ${id} has ${count} contact(s)`);
  await repo().remove(provincia);
}
```

Es casi igual que el servicio de contactos, salvo en tres funciones:

### 4.4.1 findAll con QueryBuilder

En el listado de provincias queremos mostrar cuántos contactos tiene cada una. Podríamos cargar todas las provincias con todos sus contactos y contarlos en JavaScript, pero sería muy ineficiente. Es mucho mejor que lo cuente la base de datos con un `COUNT` y un `GROUP BY`.

Para eso usamos el **QueryBuilder**, que permite construir la consulta paso a paso:

* `createQueryBuilder('p')`: empieza una consulta sobre `provincia` con el alias `p`.
* `leftJoin('p.contactos', 'c')`: hace un `LEFT JOIN` con los contactos usando la relación que definimos en la entidad. Es `LEFT` para que también aparezcan las provincias sin contactos.
* `select` y `addSelect`: las columnas que queremos, con su alias.
* `groupBy` y `orderBy`: el `GROUP BY` y el `ORDER BY`.
* `getRawMany()`: ejecuta la consulta y devuelve **filas planas** (objetos normales), no entidades. Lo necesitamos porque `numContactos` no es una columna de la entidad.

SQLite puede devolver el `COUNT` como texto, por eso al final lo convertimos a número con `Number`.

### 4.4.2 findOne con relations

La opción `relations` le dice a TypeORM qué relaciones tiene que cargar con un `JOIN`. Con `{ contactos: true }`, `provincia.contactos` será un array con sus contactos. Si no lo pedimos, la propiedad `contactos` no existirá.

> -info-**Carga perezosa**
>
> En Doctrine las relaciones se cargan solas cuando accedes a ellas (*lazy loading*). En TypeORM, por defecto, **no**: si no pides la relación con `relations`, no se carga. Esto evita consultas ocultas, pero hay que acordarse de pedirla.

### 4.4.3 remove

Antes de borrar contamos los contactos de la provincia con `countBy`. Fíjate en cómo se filtra por una relación: `{ provincia: { id } }`. Si tiene contactos, lanzamos un 409 con un mensaje claro en lugar de dejar que falle la base de datos.

## 4.5 Validación, rutas y vistas de provincias

El resto de archivos de provincias siguen exactamente el mismo esquema que los de contactos.

`src/provincias/provincias.validation.js`:

```js
import { HttpError } from '../errors.js';

const ALLOWED = ['nombre'];

// partial = true para PATCH (todos los campos opcionales)
export function validateProvincia(body, { partial = false } = {}) {
  if (typeof body !== 'object' || body === null || Array.isArray(body)) {
    throw new HttpError(400, 'Body must be a JSON object');
  }

  const errors = [];

  for (const key of Object.keys(body)) {
    if (!ALLOWED.includes(key)) errors.push(`property ${key} should not exist`);
  }

  if (!partial || body.nombre !== undefined) {
    if (typeof body.nombre !== 'string' || body.nombre.trim() === '') errors.push('nombre should not be empty');
    else if (body.nombre.length > 100) errors.push('nombre must be at most 100 characters');
  }

  if (errors.length) throw new HttpError(400, errors);

  return body.nombre === undefined ? {} : { nombre: body.nombre.trim() };
}
```

`src/provincias/provincias.api.js`:

```js
import { Router } from 'express';
import { parseId } from '../contacts/contacts.validation.js';
import * as service from './provincias.service.js';
import { validateProvincia } from './provincias.validation.js';

const router = Router();

router.get('/', async (req, res) => {
  res.json(await service.findAll());
});

// Incluye los contactos de la provincia
router.get('/:id', async (req, res) => {
  res.json(await service.findOne(parseId(req.params.id), { withContactos: true }));
});

router.post('/', async (req, res) => {
  const data = validateProvincia(req.body);
  res.status(201).json(await service.create(data));
});

router.patch('/:id', async (req, res) => {
  const id = parseId(req.params.id);
  const data = validateProvincia(req.body, { partial: true });
  res.json(await service.update(id, data));
});

// 409 si la provincia tiene contactos
router.delete('/:id', async (req, res) => {
  await service.remove(parseId(req.params.id));
  res.status(204).end();
});

export default router;
```

`src/provincias/provincias.web.js`:

```js
import { Router } from 'express';
import { parseId } from '../contacts/contacts.validation.js';
import { HttpError } from '../errors.js';
import * as service from './provincias.service.js';
import { validateProvincia } from './provincias.validation.js';

const router = Router();

const MESSAGES = {
  created: 'Provincia creada.',
  updated: 'Provincia actualizada.',
  deleted: 'Provincia eliminada.',
};

const ERRORS = {
  'in-use': 'No se puede eliminar una provincia que tiene contactos.',
};

function renderFormOnError(res, err, view) {
  if (err instanceof HttpError && (err.status === 400 || err.status === 409)) {
    return res.status(err.status).render('provincias/form', {
      ...view,
      errors: err.details ?? [err.message],
    });
  }
  throw err;
}

router.get('/', async (req, res) => {
  res.render('provincias/index', {
    title: 'Provincias',
    provincias: await service.findAll(),
    message: MESSAGES[req.query.msg],
    error: ERRORS[req.query.error],
  });
});

router.get('/new', (req, res) => {
  res.render('provincias/form', { title: 'Nueva provincia', provincia: {}, action: '/provincias', errors: [] });
});

router.post('/', async (req, res) => {
  try {
    await service.create(validateProvincia(req.body));
    res.redirect('/provincias?msg=created');
  } catch (err) {
    renderFormOnError(res, err, { title: 'Nueva provincia', provincia: req.body, action: '/provincias' });
  }
});

router.get('/:id/edit', async (req, res) => {
  const provincia = await service.findOne(parseId(req.params.id));
  res.render('provincias/form', {
    title: 'Editar provincia', provincia, action: `/provincias/${provincia.id}/edit`, errors: [],
  });
});

router.post('/:id/edit', async (req, res) => {
  const id = parseId(req.params.id);
  try {
    await service.update(id, validateProvincia(req.body));
    res.redirect('/provincias?msg=updated');
  } catch (err) {
    renderFormOnError(res, err, {
      title: 'Editar provincia', provincia: { id, ...req.body }, action: `/provincias/${id}/edit`,
    });
  }
});

router.post('/:id/delete', async (req, res) => {
  try {
    await service.remove(parseId(req.params.id));
    res.redirect('/provincias?msg=deleted');
  } catch (err) {
    if (err instanceof HttpError && err.status === 409) return res.redirect('/provincias?error=in-use');
    throw err;
  }
});

export default router;
```

La única diferencia con contactos está en el borrado: si la provincia tiene contactos (409) redirigimos al listado con `?error=in-use`, que muestra el mensaje correspondiente del objeto `ERRORS`.

Las vistas. `src/views/provincias/index.ejs`:

```html
<%- include('../partials/header') %>

<div class="page-head">
  <h1>Provincias</h1>
  <a href="/provincias/new" class="btn btn-primary">+ Nueva provincia</a>
</div>

<% if (message) { %>
  <p class="alert alert-success"><%= message %></p>
<% } %>
<% if (error) { %>
  <p class="alert alert-error"><%= error %></p>
<% } %>

<% if (provincias.length === 0) { %>
  <p class="empty">Todavía no hay provincias.</p>
<% } else { %>
  <table class="table">
    <thead>
      <tr><th>ID</th><th>Nombre</th><th>Contactos</th><th></th></tr>
    </thead>
    <tbody>
      <% provincias.forEach((p) => { %>
        <tr>
          <td><%= p.id %></td>
          <td><%= p.nombre %></td>
          <td><a href="/contacts?provincia=<%= p.id %>"><%= p.numContactos %></a></td>
          <td class="actions">
            <a href="/provincias/<%= p.id %>/edit" class="btn">Editar</a>
            <form action="/provincias/<%= p.id %>/delete" method="post"
                  onsubmit="return confirm('¿Eliminar <%= p.nombre.replace(/'/g, '') %>?')">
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

El número de contactos es un enlace a `/contacts?provincia=ID`, que mostrará los contactos de esa provincia. Lo programaremos en el siguiente apartado.

`src/views/provincias/form.ejs`:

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
    <input type="text" name="nombre" value="<%= provincia.nombre ?? '' %>" maxlength="100" required autofocus>
  </label>
  <div class="form-actions">
    <button type="submit" class="btn btn-primary">Guardar</button>
    <a href="/provincias" class="btn">Cancelar</a>
  </div>
</form>

<%- include('../partials/footer') %>
```

Montamos los routers en `src/app.js`:

```js
import provinciasApi from './provincias/provincias.api.js';
import provinciasWeb from './provincias/provincias.web.js';
// ...
app.use('/api/provincias', provinciasApi);
app.use('/provincias', provinciasWeb);
```

Y añadimos el enlace en el menú de `src/views/partials/header.ejs`:

```html
    <nav class="nav">
      <a href="/contacts" class="btn">Contactos</a>
      <a href="/provincias" class="btn">Provincias</a>
    </nav>
```

Entra en `http://localhost:3000/provincias` y crea algunas provincias.

## 4.6 Asignar la provincia a un contacto

Ahora tenemos que poder elegir la provincia en el formulario de contactos. Desde el formulario llegará un campo `provinciaId` con el id de la provincia (o vacío).

### 4.6.1 Validación

En `src/contacts/contacts.validation.js` añadimos `provinciaId` a los campos permitidos y lo validamos:

```js
const ALLOWED = ['name', 'email', 'provinciaId'];
```

```js
  if (!partial || body.email !== undefined) {
    if (typeof body.email !== 'string' || !EMAIL_RE.test(body.email)) errors.push('email must be an email');
  }

  // provinciaId es opcional: un entero positivo, o null / '' para dejar el contacto sin provincia.
  // Desde un formulario HTML llega como texto ("3"), desde la API como número (3).
  let provinciaId = body.provinciaId;
  if (provinciaId === '' || provinciaId === null) provinciaId = null;
  else if (provinciaId !== undefined) {
    provinciaId = Number(provinciaId);
    if (!Number.isInteger(provinciaId) || provinciaId < 1) errors.push('provinciaId must be a positive integer or null');
  }

  if (errors.length) throw new HttpError(400, errors);

  // Devolvemos solo los campos permitidos (equivale a "whitelist")
  const data = Object.fromEntries(['name', 'email'].filter((k) => body[k] !== undefined).map((k) => [k, body[k]]));
  if (provinciaId !== undefined) data.provinciaId = provinciaId;
  return data;
}
```

Fíjate en que distinguimos tres casos:

* `undefined` (no se envía): no se toca la provincia. Es útil en un `PATCH`.
* `null` o `''`: el contacto se queda **sin** provincia.
* Un número: el id de la provincia.

### 4.6.2 Servicio

En el servicio hay que convertir el `provinciaId` en un objeto `Provincia`, porque la relación `contact.provincia` es un objeto, no un número. Así queda `src/contacts/contacts.service.js`:

```js
import { AppDataSource, isUniqueViolation } from '../data-source.js';
import { Contact } from '../entities/Contact.js';
import { Provincia } from '../entities/Provincia.js';
import { HttpError } from '../errors.js';

// El repositorio es el objeto que sabe guardar y recuperar entidades Contact
const repo = () => AppDataSource.getRepository(Contact);

async function save(contact) {
  try {
    return await repo().save(contact);
  } catch (e) {
    if (isUniqueViolation(e)) throw new HttpError(409, 'Email already in use');
    throw e;
  }
}

// Convierte provinciaId en la entidad Provincia (o null). Así TypeORM sabe qué
// valor poner en la clave ajena provincia_id.
async function findProvincia(provinciaId) {
  if (provinciaId === null) return null;
  const provincia = await AppDataSource.getRepository(Provincia).findOneBy({ id: provinciaId });
  if (!provincia) throw new HttpError(400, `Provincia ${provinciaId} does not exist`);
  return provincia;
}

// relations: { provincia: true } hace un LEFT JOIN y rellena contact.provincia
export function findAll({ provinciaId } = {}) {
  return repo().find({
    where: provinciaId ? { provincia: { id: provinciaId } } : {},
    relations: { provincia: true },
    order: { id: 'ASC' },
  });
}

export async function findOne(id) {
  const contact = await repo().findOne({ where: { id }, relations: { provincia: true } });
  if (!contact) throw new HttpError(404, `Contact ${id} not found`);
  return contact;
}

export async function create({ name, email, provinciaId = null }) {
  const contact = new Contact(name, email);
  contact.provincia = await findProvincia(provinciaId);
  return save(contact); // INSERT
}

export async function update(id, { provinciaId, ...data }) {
  const contact = await findOne(id);
  Object.assign(contact, data); // modificamos la entidad...
  if (provinciaId !== undefined) contact.provincia = await findProvincia(provinciaId);
  return save(contact);         // ...y save() detecta que ya existe: UPDATE
}

export async function remove(id) {
  const contact = await findOne(id);
  await repo().remove(contact); // DELETE
}
```

Los cambios son:

* `findProvincia` busca la provincia por id. Si no existe lanza un 400, porque es un dato incorrecto enviado por el usuario.
* `findAll` y `findOne` cargan la provincia de cada contacto con `relations: { provincia: true }`.
* `findAll` admite opcionalmente un `provinciaId` para filtrar los contactos de una provincia.
* `create` y `update` asignan el objeto `Provincia` a `contact.provincia`. Al hacer `save`, TypeORM se encarga de poner su `id` en la columna `provincia_id`.

> -info-**Igual que en Doctrine**
>
> En Doctrine tampoco se asigna el id de la provincia: se hace `$contacto->setProvincia($provincia)` con el objeto. El ORM sabe que tiene que guardar en la clave ajena el id de ese objeto.

### 4.6.3 Rutas web

El formulario de contactos necesita la lista de provincias para el desplegable, así que en lugar de llamar a `res.render` directamente, creamos una función `renderForm` que la añade siempre. Así queda `src/contacts/contacts.web.js`:

```js
import { Router } from 'express';
import { HttpError } from '../errors.js';
import * as provincias from '../provincias/provincias.service.js';
import * as service from './contacts.service.js';
import { parseId, validateContact } from './contacts.validation.js';

const router = Router();

const MESSAGES = {
  created: 'Contacto creado.',
  updated: 'Contacto actualizado.',
  deleted: 'Contacto eliminado.',
};

// El formulario necesita la lista de provincias para el <select>
async function renderForm(res, view, status = 200) {
  res.status(status).render('contacts/form', { errors: [], ...view, provincias: await provincias.findAll() });
}

async function renderFormOnError(res, err, view) {
  if (err instanceof HttpError && (err.status === 400 || err.status === 409)) {
    return renderForm(res, { ...view, errors: err.details ?? [err.message] }, err.status);
  }
  throw err;
}

// Valores del formulario a partir del body recibido
const fromBody = (body) => ({ name: body.name, email: body.email, provinciaId: body.provinciaId });

router.get('/', async (req, res) => {
  // ?provincia=3 filtra los contactos de esa provincia
  const provincia = req.query.provincia ? await provincias.findOne(parseId(req.query.provincia)) : undefined;
  res.render('contacts/index', {
    title: 'Contactos',
    contacts: await service.findAll({ provinciaId: provincia?.id }),
    provincia,
    message: MESSAGES[req.query.msg],
  });
});

router.get('/new', async (req, res) => {
  await renderForm(res, { title: 'Nuevo contacto', contact: {}, action: '/contacts' });
});

router.post('/', async (req, res) => {
  try {
    await service.create(validateContact(req.body));
    res.redirect('/contacts?msg=created');
  } catch (err) {
    await renderFormOnError(res, err, { title: 'Nuevo contacto', contact: fromBody(req.body), action: '/contacts' });
  }
});

router.get('/:id/edit', async (req, res) => {
  const contact = await service.findOne(parseId(req.params.id));
  await renderForm(res, {
    title: 'Editar contacto',
    contact: { ...contact, provinciaId: contact.provincia?.id },
    action: `/contacts/${contact.id}/edit`,
  });
});

// Los formularios HTML solo admiten GET y POST, así que no usamos PATCH aquí
router.post('/:id/edit', async (req, res) => {
  const id = parseId(req.params.id);
  try {
    await service.update(id, validateContact(req.body));
    res.redirect('/contacts?msg=updated');
  } catch (err) {
    await renderFormOnError(res, err, {
      title: 'Editar contacto', contact: { id, ...fromBody(req.body) }, action: `/contacts/${id}/edit`,
    });
  }
});

router.post('/:id/delete', async (req, res) => {
  await service.remove(parseId(req.params.id));
  res.redirect('/contacts?msg=deleted');
});

export default router;
```

Fíjate en:

* `req.query.provincia` lee el parámetro `?provincia=3` de la URL. Si existe, cargamos la provincia (para mostrar su nombre en el título) y filtramos los contactos.
* Al editar pasamos al formulario `provinciaId: contact.provincia?.id`, para que el desplegable aparezca con la provincia actual seleccionada. El operador `?.` devuelve `undefined` si el contacto no tiene provincia, en lugar de dar un error.
* `fromBody` copia solo los campos que el formulario necesita del `req.body`.

### 4.6.4 Vistas de contactos

En `src/views/contacts/form.ejs` añadimos el desplegable debajo del email:

```html
  <label>
    Provincia
    <select name="provinciaId">
      <option value="">— Sin provincia —</option>
      <% provincias.forEach((p) => { %>
        <option value="<%= p.id %>" <%= String(p.id) === String(contact.provinciaId) ? 'selected' : '' %>><%= p.nombre %></option>
      <% }) %>
    </select>
  </label>
```

Comparamos los ids con `String()` porque, cuando el formulario se vuelve a pintar con errores, `contact.provinciaId` viene del `req.body` y es un texto (`"3"`), mientras que `p.id` es un número (`3`).

En `src/views/contacts/index.ejs` cambiamos el título, añadimos un enlace para quitar el filtro y una columna con la provincia:

```html
<div class="page-head">
  <h1>Contactos<% if (provincia) { %> de <%= provincia.nombre %><% } %></h1>
  <a href="/contacts/new" class="btn btn-primary">+ Nuevo contacto</a>
</div>

<% if (message) { %>
  <p class="alert alert-success"><%= message %></p>
<% } %>

<% if (provincia) { %>
  <p><a href="/contacts">← Ver todos los contactos</a></p>
<% } %>
```

```html
    <thead>
      <tr><th>ID</th><th>Nombre</th><th>Email</th><th>Provincia</th><th></th></tr>
    </thead>
    <tbody>
      <% contacts.forEach((c) => { %>
        <tr>
          <td><%= c.id %></td>
          <td><%= c.name %></td>
          <td><a href="mailto:<%= c.email %>"><%= c.email %></a></td>
          <td><%= c.provincia?.nombre ?? '—' %></td>
```

Ahora comprueba que:

* Puedes asignar una provincia a un contacto y cambiársela.
* En el listado de provincias aparece el número de contactos, y al pulsarlo se ven los contactos de esa provincia.
* No puedes borrar una provincia que tenga contactos.

Por la API también se puede asignar la provincia:

```bash
curl -X PATCH http://localhost:3000/api/contacts/2 \
  -H "Content-Type: application/json" \
  -d '{"provinciaId": 1}'

curl http://localhost:3000/api/provincias/1
```

La segunda petición devuelve la provincia con el array `contactos`.

Haz commit:

```bash
git add .
git commit -m "Añadir provincia"
```

## 4.7 Países

Vamos a añadir ahora la relación entre países y provincias. Es **exactamente lo mismo** que hemos hecho entre provincias y contactos, pero un nivel más arriba. Antes de seguir leyendo, intenta hacerlo tú.

> -hint-**Ejercicio**
>
> Crea la entidad `Pais` y la relación 1:N con `Provincia`. Haz el CRUD de países (servicio, validación, web, API y vistas) y añade un desplegable de país en el formulario de provincias. No se debe poder borrar un país que tenga provincias.

A continuación tienes la solución.

### 4.7.1 La entidad Pais

`src/entities/Pais.js`:

```js
import { EntitySchema } from 'typeorm';

export class Pais {
  constructor(nombre) {
    this.nombre = nombre;
  }
}

// Lado "1" de la relación 1:N: un país tiene muchas provincias.
// La clave ajena (pais_id) vive en la tabla provincia, no aquí;
// por eso esta relación es solo la inversa de la que define Provincia.
export const PaisSchema = new EntitySchema({
  name: 'Pais',
  target: Pais,
  tableName: 'pais',
  columns: {
    id:     { type: 'integer', primary: true, generated: true },
    nombre: { type: 'varchar', length: 100, unique: true },
  },
  relations: {
    provincias: {
      type: 'one-to-many',
      target: 'Provincia',
      inverseSide: 'pais', // propiedad de Provincia que apunta aquí
    },
  },
});
```

Ahora `Provincia` participa en dos relaciones: es el lado "1" frente a `Contact` y el lado "N" frente a `Pais`. `src/entities/Provincia.js` queda así:

```js
import { EntitySchema } from 'typeorm';

export class Provincia {
  constructor(nombre) {
    this.nombre = nombre;
  }
}

// Provincia participa en dos relaciones 1:N:
//  - es el lado "1" frente a Contact (una provincia tiene muchos contactos)
//  - es el lado "N" frente a Pais (muchas provincias pertenecen a un país)
export const ProvinciaSchema = new EntitySchema({
  name: 'Provincia',
  target: Provincia,
  tableName: 'provincia',
  columns: {
    id:     { type: 'integer', primary: true, generated: true },
    nombre: { type: 'varchar', length: 100, unique: true },
  },
  relations: {
    // Inversa de Contact.provincia: la clave ajena (provincia_id) vive en la tabla contact
    contactos: {
      type: 'one-to-many',
      target: 'Contact',
      inverseSide: 'provincia', // propiedad de Contact que apunta aquí
    },
    // Lado "N" de la relación con Pais: muchas provincias pertenecen a un país.
    // Crea la columna pais_id (clave ajena) en la tabla provincia.
    pais: {
      type: 'many-to-one',
      target: 'Pais',
      inverseSide: 'provincias', // propiedad de Pais que apunta aquí
      joinColumn: { name: 'pais_id' },
      nullable: true,        // una provincia puede no tener país
      onDelete: 'RESTRICT',  // no se puede borrar un país con provincias
    },
  },
});
```

Y registramos la entidad en `src/data-source.js`:

```js
import { ContactSchema } from './entities/Contact.js';
import { PaisSchema } from './entities/Pais.js';
import { ProvinciaSchema } from './entities/Provincia.js';
// ...
  entities: [ContactSchema, PaisSchema, ProvinciaSchema],
```

### 4.7.2 El CRUD de países

Los archivos de países son una copia de los de provincias (en su primera versión) cambiando los nombres.

`src/paises/paises.service.js`:

```js
import { AppDataSource, isUniqueViolation } from '../data-source.js';
import { Pais } from '../entities/Pais.js';
import { Provincia } from '../entities/Provincia.js';
import { HttpError } from '../errors.js';

const repo = () => AppDataSource.getRepository(Pais);

async function save(pais) {
  try {
    return await repo().save(pais);
  } catch (e) {
    if (isUniqueViolation(e)) throw new HttpError(409, 'Pais already exists');
    throw e;
  }
}

// Con QueryBuilder añadimos a cada país el número de provincias (numProvincias)
// sin tener que cargar todas las provincias:
//   SELECT p.id, p.nombre, COUNT(pr.id) AS numProvincias
//   FROM pais p LEFT JOIN provincia pr ON pr.pais_id = p.id
//   GROUP BY p.id ORDER BY p.nombre
export async function findAll() {
  const rows = await repo()
    .createQueryBuilder('p')
    .leftJoin('p.provincias', 'pr')
    .select('p.id', 'id')
    .addSelect('p.nombre', 'nombre')
    .addSelect('COUNT(pr.id)', 'numProvincias')
    .groupBy('p.id')
    .orderBy('p.nombre', 'ASC')
    .getRawMany(); // filas planas, no entidades
  return rows.map((r) => ({ ...r, numProvincias: Number(r.numProvincias) }));
}

// relations: carga también las provincias del país (JOIN)
export async function findOne(id, { withProvincias = false } = {}) {
  const pais = await repo().findOne({
    where: { id },
    relations: withProvincias ? { provincias: true } : {},
  });
  if (!pais) throw new HttpError(404, `Pais ${id} not found`);
  return pais;
}

export function create({ nombre }) {
  return save(new Pais(nombre));
}

export async function update(id, data) {
  const pais = await findOne(id);
  Object.assign(pais, data);
  return save(pais);
}

export async function remove(id) {
  const pais = await findOne(id);
  const count = await AppDataSource.getRepository(Provincia).countBy({ pais: { id } });
  if (count > 0) throw new HttpError(409, `Pais ${id} has ${count} provincia(s)`);
  await repo().remove(pais);
}
```

`src/paises/paises.validation.js`:

```js
import { HttpError } from '../errors.js';

const ALLOWED = ['nombre'];

// partial = true para PATCH (todos los campos opcionales)
export function validatePais(body, { partial = false } = {}) {
  if (typeof body !== 'object' || body === null || Array.isArray(body)) {
    throw new HttpError(400, 'Body must be a JSON object');
  }

  const errors = [];

  for (const key of Object.keys(body)) {
    if (!ALLOWED.includes(key)) errors.push(`property ${key} should not exist`);
  }

  if (!partial || body.nombre !== undefined) {
    if (typeof body.nombre !== 'string' || body.nombre.trim() === '') errors.push('nombre should not be empty');
    else if (body.nombre.length > 100) errors.push('nombre must be at most 100 characters');
  }

  if (errors.length) throw new HttpError(400, errors);

  return body.nombre === undefined ? {} : { nombre: body.nombre.trim() };
}
```

`src/paises/paises.api.js`:

```js
import { Router } from 'express';
import { parseId } from '../contacts/contacts.validation.js';
import * as service from './paises.service.js';
import { validatePais } from './paises.validation.js';

const router = Router();

router.get('/', async (req, res) => {
  res.json(await service.findAll());
});

// Incluye las provincias del pais
router.get('/:id', async (req, res) => {
  res.json(await service.findOne(parseId(req.params.id), { withProvincias: true }));
});

router.post('/', async (req, res) => {
  const data = validatePais(req.body);
  res.status(201).json(await service.create(data));
});

router.patch('/:id', async (req, res) => {
  const id = parseId(req.params.id);
  const data = validatePais(req.body, { partial: true });
  res.json(await service.update(id, data));
});

// 409 si el país tiene provincias
router.delete('/:id', async (req, res) => {
  await service.remove(parseId(req.params.id));
  res.status(204).end();
});

export default router;
```

`src/paises/paises.web.js`:

```js
import { Router } from 'express';
import { parseId } from '../contacts/contacts.validation.js';
import { HttpError } from '../errors.js';
import * as service from './paises.service.js';
import { validatePais } from './paises.validation.js';

const router = Router();

const MESSAGES = {
  created: 'País creado.',
  updated: 'País actualizado.',
  deleted: 'País eliminado.',
};

const ERRORS = {
  'in-use': 'No se puede eliminar un país que tiene provincias.',
};

function renderFormOnError(res, err, view) {
  if (err instanceof HttpError && (err.status === 400 || err.status === 409)) {
    return res.status(err.status).render('paises/form', {
      ...view,
      errors: err.details ?? [err.message],
    });
  }
  throw err;
}

router.get('/', async (req, res) => {
  res.render('paises/index', {
    title: 'Países',
    paises: await service.findAll(),
    message: MESSAGES[req.query.msg],
    error: ERRORS[req.query.error],
  });
});

router.get('/new', (req, res) => {
  res.render('paises/form', { title: 'Nuevo país', pais: {}, action: '/paises', errors: [] });
});

router.post('/', async (req, res) => {
  try {
    await service.create(validatePais(req.body));
    res.redirect('/paises?msg=created');
  } catch (err) {
    renderFormOnError(res, err, { title: 'Nuevo país', pais: req.body, action: '/paises' });
  }
});

router.get('/:id/edit', async (req, res) => {
  const pais = await service.findOne(parseId(req.params.id));
  res.render('paises/form', {
    title: 'Editar país', pais, action: `/paises/${pais.id}/edit`, errors: [],
  });
});

router.post('/:id/edit', async (req, res) => {
  const id = parseId(req.params.id);
  try {
    await service.update(id, validatePais(req.body));
    res.redirect('/paises?msg=updated');
  } catch (err) {
    renderFormOnError(res, err, {
      title: 'Editar país', pais: { id, ...req.body }, action: `/paises/${id}/edit`,
    });
  }
});

router.post('/:id/delete', async (req, res) => {
  try {
    await service.remove(parseId(req.params.id));
    res.redirect('/paises?msg=deleted');
  } catch (err) {
    if (err instanceof HttpError && err.status === 409) return res.redirect('/paises?error=in-use');
    throw err;
  }
});

export default router;
```

`src/views/paises/index.ejs`:

```html
<%- include('../partials/header') %>

<div class="page-head">
  <h1>Países</h1>
  <a href="/paises/new" class="btn btn-primary">+ Nuevo país</a>
</div>

<% if (message) { %>
  <p class="alert alert-success"><%= message %></p>
<% } %>
<% if (error) { %>
  <p class="alert alert-error"><%= error %></p>
<% } %>

<% if (paises.length === 0) { %>
  <p class="empty">Todavía no hay países.</p>
<% } else { %>
  <table class="table">
    <thead>
      <tr><th>ID</th><th>Nombre</th><th>Provincias</th><th></th></tr>
    </thead>
    <tbody>
      <% paises.forEach((p) => { %>
        <tr>
          <td><%= p.id %></td>
          <td><%= p.nombre %></td>
          <td><a href="/provincias?pais=<%= p.id %>"><%= p.numProvincias %></a></td>
          <td class="actions">
            <a href="/paises/<%= p.id %>/edit" class="btn">Editar</a>
            <form action="/paises/<%= p.id %>/delete" method="post"
                  onsubmit="return confirm('¿Eliminar <%= p.nombre.replace(/'/g, '') %>?')">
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

`src/views/paises/form.ejs`:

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
    <input type="text" name="nombre" value="<%= pais.nombre ?? '' %>" maxlength="100" required autofocus>
  </label>
  <div class="form-actions">
    <button type="submit" class="btn btn-primary">Guardar</button>
    <a href="/paises" class="btn">Cancelar</a>
  </div>
</form>

<%- include('../partials/footer') %>
```

Los montamos en `src/app.js`:

```js
import paisesApi from './paises/paises.api.js';
import paisesWeb from './paises/paises.web.js';
// ...
app.use('/api/paises', paisesApi);
app.use('/paises', paisesWeb);
```

Y añadimos el enlace *Países* al menú de `header.ejs`:

```html
      <a href="/paises" class="btn">Países</a>
```

### 4.7.3 Asignar el país a una provincia

Ahora hacemos con las provincias lo mismo que hicimos con los contactos en el apartado 4.6.

En `src/provincias/provincias.validation.js` añadimos `paisId`:

```js
import { HttpError } from '../errors.js';

const ALLOWED = ['nombre', 'paisId'];

// partial = true para PATCH (todos los campos opcionales)
export function validateProvincia(body, { partial = false } = {}) {
  if (typeof body !== 'object' || body === null || Array.isArray(body)) {
    throw new HttpError(400, 'Body must be a JSON object');
  }

  const errors = [];

  for (const key of Object.keys(body)) {
    if (!ALLOWED.includes(key)) errors.push(`property ${key} should not exist`);
  }

  if (!partial || body.nombre !== undefined) {
    if (typeof body.nombre !== 'string' || body.nombre.trim() === '') errors.push('nombre should not be empty');
    else if (body.nombre.length > 100) errors.push('nombre must be at most 100 characters');
  }

  // paisId es opcional: un entero positivo, o null / '' para dejar la provincia sin país.
  // Desde un formulario HTML llega como texto ("3"), desde la API como número (3).
  let paisId = body.paisId;
  if (paisId === '' || paisId === null) paisId = null;
  else if (paisId !== undefined) {
    paisId = Number(paisId);
    if (!Number.isInteger(paisId) || paisId < 1) errors.push('paisId must be a positive integer or null');
  }

  if (errors.length) throw new HttpError(400, errors);

  const data = body.nombre === undefined ? {} : { nombre: body.nombre.trim() };
  if (paisId !== undefined) data.paisId = paisId;
  return data;
}
```

En `src/provincias/provincias.service.js` añadimos `findPais` y modificamos `findAll`, `findOne`, `create` y `update`:

```js
import { AppDataSource, isUniqueViolation } from '../data-source.js';
import { Contact } from '../entities/Contact.js';
import { Pais } from '../entities/Pais.js';
import { Provincia } from '../entities/Provincia.js';
import { HttpError } from '../errors.js';

const repo = () => AppDataSource.getRepository(Provincia);

async function save(provincia) {
  try {
    return await repo().save(provincia);
  } catch (e) {
    if (isUniqueViolation(e)) throw new HttpError(409, 'Provincia already exists');
    throw e;
  }
}

// Convierte paisId en la entidad Pais (o null), igual que hace contacts.service con la provincia
async function findPais(paisId) {
  if (paisId === null) return null;
  const pais = await AppDataSource.getRepository(Pais).findOneBy({ id: paisId });
  if (!pais) throw new HttpError(400, `Pais ${paisId} does not exist`);
  return pais;
}

// Con QueryBuilder añadimos a cada provincia el número de contactos (numContactos)
// y los datos de su país, sin tener que cargar todos los contactos:
//   SELECT p.id, p.nombre, pa.id AS paisId, pa.nombre AS paisNombre, COUNT(c.id) AS numContactos
//   FROM provincia p LEFT JOIN contact c ON c.provincia_id = p.id
//                    LEFT JOIN pais pa ON pa.id = p.pais_id
//   WHERE pa.id = :paisId (opcional)
//   GROUP BY p.id ORDER BY p.nombre
export async function findAll({ paisId } = {}) {
  const qb = repo()
    .createQueryBuilder('p')
    .leftJoin('p.contactos', 'c')
    .leftJoin('p.pais', 'pa')
    .select('p.id', 'id')
    .addSelect('p.nombre', 'nombre')
    .addSelect('pa.id', 'paisId')
    .addSelect('pa.nombre', 'paisNombre')
    .addSelect('COUNT(c.id)', 'numContactos')
    .groupBy('p.id')
    .orderBy('p.nombre', 'ASC');
  if (paisId) qb.where('pa.id = :paisId', { paisId });
  const rows = await qb.getRawMany(); // filas planas, no entidades
  return rows.map(({ paisId, paisNombre, ...r }) => ({
    ...r,
    numContactos: Number(r.numContactos),
    pais: paisId ? { id: paisId, nombre: paisNombre } : null,
  }));
}

// relations: carga también el país y, si se pide, los contactos de la provincia (JOIN)
export async function findOne(id, { withContactos = false } = {}) {
  const provincia = await repo().findOne({
    where: { id },
    relations: { pais: true, contactos: withContactos },
  });
  if (!provincia) throw new HttpError(404, `Provincia ${id} not found`);
  return provincia;
}

export async function create({ nombre, paisId = null }) {
  const provincia = new Provincia(nombre);
  provincia.pais = await findPais(paisId);
  return save(provincia);
}

export async function update(id, { paisId, ...data }) {
  const provincia = await findOne(id);
  Object.assign(provincia, data);
  if (paisId !== undefined) provincia.pais = await findPais(paisId);
  return save(provincia);
}

export async function remove(id) {
  const provincia = await findOne(id);
  const count = await AppDataSource.getRepository(Contact).countBy({ provincia: { id } });
  if (count > 0) throw new HttpError(409, `Provincia ${id} has ${count} contact(s)`);
  await repo().remove(provincia);
}
```

Fíjate en `findAll`:

* Hacemos un segundo `leftJoin` con el país y seleccionamos su `id` y su `nombre`.
* Si nos pasan un `paisId`, añadimos un `where`. Los valores **nunca** se concatenan en el texto de la consulta: se usan parámetros con nombre (`:paisId`) y se pasan aparte. Así evitamos la inyección SQL.
* Como `getRawMany` devuelve filas planas, al final agrupamos `paisId` y `paisNombre` en un objeto `pais`, para que la vista pueda usar `p.pais?.nombre` igual que con una entidad.

En `src/provincias/provincias.web.js` hacemos los mismos cambios que en contactos: `renderForm` con la lista de países, `fromBody`, el filtro `?pais=` y `paisId` al editar:

```js
import { Router } from 'express';
import { parseId } from '../contacts/contacts.validation.js';
import { HttpError } from '../errors.js';
import * as paises from '../paises/paises.service.js';
import * as service from './provincias.service.js';
import { validateProvincia } from './provincias.validation.js';

const router = Router();

const MESSAGES = {
  created: 'Provincia creada.',
  updated: 'Provincia actualizada.',
  deleted: 'Provincia eliminada.',
};

const ERRORS = {
  'in-use': 'No se puede eliminar una provincia que tiene contactos.',
};

// El formulario necesita la lista de países para el <select>
async function renderForm(res, view, status = 200) {
  res.status(status).render('provincias/form', { errors: [], ...view, paises: await paises.findAll() });
}

async function renderFormOnError(res, err, view) {
  if (err instanceof HttpError && (err.status === 400 || err.status === 409)) {
    return renderForm(res, { ...view, errors: err.details ?? [err.message] }, err.status);
  }
  throw err;
}

// Valores del formulario a partir del body recibido
const fromBody = (body) => ({ nombre: body.nombre, paisId: body.paisId });

router.get('/', async (req, res) => {
  // ?pais=3 filtra las provincias de ese país
  const pais = req.query.pais ? await paises.findOne(parseId(req.query.pais)) : undefined;
  res.render('provincias/index', {
    title: 'Provincias',
    provincias: await service.findAll({ paisId: pais?.id }),
    pais,
    message: MESSAGES[req.query.msg],
    error: ERRORS[req.query.error],
  });
});

router.get('/new', async (req, res) => {
  await renderForm(res, { title: 'Nueva provincia', provincia: {}, action: '/provincias' });
});

router.post('/', async (req, res) => {
  try {
    await service.create(validateProvincia(req.body));
    res.redirect('/provincias?msg=created');
  } catch (err) {
    await renderFormOnError(res, err, { title: 'Nueva provincia', provincia: fromBody(req.body), action: '/provincias' });
  }
});

router.get('/:id/edit', async (req, res) => {
  const provincia = await service.findOne(parseId(req.params.id));
  await renderForm(res, {
    title: 'Editar provincia',
    provincia: { ...provincia, paisId: provincia.pais?.id },
    action: `/provincias/${provincia.id}/edit`,
  });
});

router.post('/:id/edit', async (req, res) => {
  const id = parseId(req.params.id);
  try {
    await service.update(id, validateProvincia(req.body));
    res.redirect('/provincias?msg=updated');
  } catch (err) {
    await renderFormOnError(res, err, {
      title: 'Editar provincia', provincia: { id, ...fromBody(req.body) }, action: `/provincias/${id}/edit`,
    });
  }
});

router.post('/:id/delete', async (req, res) => {
  try {
    await service.remove(parseId(req.params.id));
    res.redirect('/provincias?msg=deleted');
  } catch (err) {
    if (err instanceof HttpError && err.status === 409) return res.redirect('/provincias?error=in-use');
    throw err;
  }
});

export default router;
```

En `src/views/provincias/form.ejs` añadimos el desplegable de país debajo del nombre:

```html
  <label>
    País
    <select name="paisId">
      <option value="">— Sin país —</option>
      <% paises.forEach((p) => { %>
        <option value="<%= p.id %>" <%= String(p.id) === String(provincia.paisId) ? 'selected' : '' %>><%= p.nombre %></option>
      <% }) %>
    </select>
  </label>
```

Y en `src/views/provincias/index.ejs` el título con el filtro, el enlace para quitarlo y la columna *País*:

```html
<div class="page-head">
  <h1>Provincias<% if (pais) { %> de <%= pais.nombre %><% } %></h1>
  <a href="/provincias/new" class="btn btn-primary">+ Nueva provincia</a>
</div>

<% if (message) { %>
  <p class="alert alert-success"><%= message %></p>
<% } %>
<% if (error) { %>
  <p class="alert alert-error"><%= error %></p>
<% } %>

<% if (pais) { %>
  <p><a href="/provincias">← Ver todas las provincias</a></p>
<% } %>
```

```html
    <thead>
      <tr><th>ID</th><th>Nombre</th><th>País</th><th>Contactos</th><th></th></tr>
    </thead>
    <tbody>
      <% provincias.forEach((p) => { %>
        <tr>
          <td><%= p.id %></td>
          <td><%= p.nombre %></td>
          <td><%= p.pais?.nombre ?? '—' %></td>
          <td><a href="/contacts?provincia=<%= p.id %>"><%= p.numContactos %></a></td>
```

Comprueba que todo funciona y haz commit:

```bash
git add .
git commit -m "Añadir país (relación 1:N con provincia)"
```

**Resumiendo:**

* En una relación 1:N, el lado `many-to-one` es el propietario y crea la clave ajena; el lado `one-to-many` es la inversa.
* A la relación se le asigna un **objeto** (`contact.provincia = provincia`), no un id.
* Las relaciones solo se cargan si se piden con `relations`.
* Para consultas con `COUNT`, `GROUP BY` o filtros complejos se usa el QueryBuilder, siempre con parámetros.
