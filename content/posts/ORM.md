---
typora-copy-images-to: ../../assets/
typora-root-url: ../../../
layout: post
slug: object-relational-mapping
conToc: true
title : Object Relational Mapping
date: 2026-12-04T19:50:07+01:00
---

## 2.1 ¿Qué es un ORM?

Un **ORM** (*Object Relational Mapping*) es una librería que nos permite trabajar con la base de datos usando **objetos** en lugar de escribir SQL. Cada tabla se representa con una clase (una **entidad**) y cada fila con un objeto de esa clase.

En Symfony el ORM es **Doctrine**; en Java, **JPA/Hibernate**. En Node.js uno de los más usados es **TypeORM**, que funciona de forma muy parecida a Doctrine:

| Concepto | Doctrine (Symfony) | TypeORM (Node) |
|---|---|---|
| Configuración de la conexión | `DATABASE_URL` en `.env` | `new DataSource({...})` |
| Entidad | Clase con atributos `#[ORM\Entity]` | Clase + `EntitySchema` |
| Repositorio | `$doctrine->getRepository(Contacto::class)` | `AppDataSource.getRepository(Contact)` |
| Buscar | `find`, `findOneBy`, `findBy`, `findAll` | `findOneBy`, `findOne`, `find` |
| Insertar / modificar | `persist` + `flush` | `save` |
| Borrar | `remove` + `flush` | `remove` |

Como base de datos usaremos **SQLite**, que guarda toda la base de datos en un único archivo y no necesita instalar ningún servidor.

## 2.2 Instalación

Instalamos TypeORM, el driver de SQLite y `reflect-metadata` (una dependencia que TypeORM necesita):

```bash
npm install typeorm reflect-metadata better-sqlite3
```

## 2.3 Configurar la conexión

La conexión con la base de datos se configura en un objeto `DataSource`. Creamos `src/data-source.js`:

```js
import 'reflect-metadata';
import { DataSource, QueryFailedError } from 'typeorm';
import { ContactSchema } from './entities/Contact.js';

export const AppDataSource = new DataSource({
  type: 'better-sqlite3',
  database: 'contacts.sqlite',
  entities: [ContactSchema],
  synchronize: true, // solo desarrollo: crea/actualiza las tablas a partir de las entidades
  logging: false,    // ponlo a true para ver en consola el SQL que genera el ORM
});

// ¿El error es una violación de UNIQUE (p. ej. email repetido)?
export const isUniqueViolation = (e) =>
  e instanceof QueryFailedError && e.driverError?.code === 'SQLITE_CONSTRAINT_UNIQUE';
```

* `type` y `database`: usamos SQLite y la base de datos se guardará en el archivo `contacts.sqlite` en la raíz del proyecto.
* `entities`: la lista de entidades que gestiona el ORM. Cada vez que creemos una entidad nueva **hay que añadirla aquí**.
* `synchronize: true`: al arrancar, TypeORM compara las entidades con las tablas y las crea o modifica para que coincidan.
* `isUniqueViolation` es una función auxiliar que usaremos para detectar cuándo falla un `INSERT` porque se repite un valor que debe ser único (por ejemplo, un email).

> -warning-**synchronize solo en desarrollo**
>
> `synchronize: true` es muy cómodo mientras desarrollamos, porque no tenemos que preocuparnos de crear las tablas. Pero en producción **no** se debe usar: si cambias una entidad, TypeORM podría borrar columnas con datos. En producción se usan **migraciones**, igual que con `make:migration` y `doctrine:migrations:migrate` en Symfony.

## 2.4 La entidad Contact

En TypeScript las entidades se definen con decoradores (`@Entity`, `@Column`...), que son muy parecidos a los atributos `#[ORM\Column]` de Doctrine. Pero en JavaScript no existen los decoradores, así que una entidad se define en dos partes:

1. Una **clase** normal de JavaScript.
2. Un **`EntitySchema`** que describe cómo se guarda esa clase en una tabla.

Creamos la carpeta `src/entities` y dentro el archivo `Contact.js`:

```js
import { EntitySchema } from 'typeorm';

// Entidad: una clase JavaScript normal. Los objetos que devuelve el repositorio
// son instancias de esta clase (como en Doctrine o JPA).
export class Contact {
  constructor(name, email) {
    this.name = name;
    this.email = email;
  }
}

// Mapeo de la entidad a la tabla. En JavaScript no hay decoradores, así que TypeORM
// usa un EntitySchema; en TypeScript serían @Entity, @PrimaryGeneratedColumn, @Column...
export const ContactSchema = new EntitySchema({
  name: 'Contact',
  target: Contact,
  tableName: 'contact',
  columns: {
    id:    { type: 'integer', primary: true, generated: true },
    name:  { type: 'varchar', length: 100 },
    email: { type: 'varchar', unique: true },
  },
});
```

* `name` es el nombre de la entidad dentro de TypeORM. Lo usaremos más adelante para definir relaciones.
* `target` es la clase asociada: cuando leamos contactos de la base de datos, TypeORM nos devolverá objetos de la clase `Contact`.
* `tableName` es el nombre de la tabla.
* En `columns` definimos cada columna con su tipo. `id` es la clave primaria y es autoincremental (`generated: true`). El `email` no se puede repetir (`unique: true`).

> -info-**¿Y el id en el constructor?**
>
> Fíjate en que el constructor no recibe el `id`. Lo asigna la base de datos al hacer el `INSERT`, y TypeORM se encarga de rellenarlo en el objeto después de guardarlo.

## 2.5 Inicializar la base de datos

Antes de levantar el servidor hay que conectarse a la base de datos. Modificamos `src/server.js`:

```js
import app from './app.js';
import { AppDataSource } from './data-source.js';

const port = process.env.PORT ?? 3000;

// Primero conectamos con la base de datos y después levantamos el servidor
await AppDataSource.initialize();
app.listen(port, () => console.log(`Servidor escuchando en http://localhost:${port}`));
```

`AppDataSource.initialize()` devuelve una promesa, por eso usamos `await`. Al estar usando módulos ES podemos usar `await` directamente en el nivel superior del archivo, sin necesidad de estar dentro de una función `async`.

Arranca la aplicación con `npm run dev`. Verás que se ha creado el archivo `contacts.sqlite`. Comprueba que se ha creado la tabla:

```bash
sqlite3 contacts.sqlite ".schema contact"
```

Debe mostrar algo como:

```sql
CREATE TABLE IF NOT EXISTS "contact" ("id" integer PRIMARY KEY AUTOINCREMENT NOT NULL, "name" varchar(100) NOT NULL, "email" varchar NOT NULL, CONSTRAINT "UQ_..." UNIQUE ("email"));
```

> -hint-**Ver el SQL**
>
> Pon `logging: true` en `src/data-source.js` y reinicia. Verás en la consola todas las sentencias SQL que ejecuta TypeORM: la creación de las tablas y, más adelante, cada `SELECT`, `INSERT`, `UPDATE` y `DELETE`. Es la mejor forma de entender qué está haciendo el ORM por debajo.

## 2.6 El repositorio

Para leer y guardar entidades se usa un **repositorio**, que se obtiene a partir del `DataSource`:

```js
const repo = AppDataSource.getRepository(Contact);
```

Estas son las operaciones básicas:

```js
await repo.find();                          // SELECT * FROM contact
await repo.findOneBy({ id });               // SELECT ... WHERE id = ?
await repo.findBy({ name: 'Ana' });         // SELECT ... WHERE name = ?
await repo.save(new Contact(name, email));  // INSERT
contact.name = 'Otro'; await repo.save(contact);  // UPDATE (la entidad ya tiene id)
await repo.remove(contact);                 // DELETE
```

* `find` admite un objeto de opciones con `where`, `order`, `relations`... y devuelve un array.
* `findOneBy` devuelve un objeto o `null` si no lo encuentra.
* `save` hace un `INSERT` si el objeto no tiene `id` y un `UPDATE` si ya lo tiene. Es el equivalente a hacer `persist` + `flush` en Doctrine.
* `remove` borra el objeto.

> -info-**Todo es asíncrono**
>
> Todas las operaciones con la base de datos devuelven una **promesa**, así que siempre hay que usar `await` (y por tanto la función que las llama debe ser `async`). Si te olvidas del `await`, en lugar de los contactos tendrás un objeto `Promise`.

## 2.7 El servicio de contactos

No vamos a usar el repositorio directamente desde las rutas. Lo encapsularemos en un **servicio** con una función por cada operación. Así las rutas de la web y las de la API (que haremos en el siguiente capítulo) podrán reutilizar el mismo código.

Creamos `src/contacts/contacts.service.js`:

```js
import { AppDataSource, isUniqueViolation } from '../data-source.js';
import { Contact } from '../entities/Contact.js';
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

export function findAll() {
  return repo().find({ order: { id: 'ASC' } });
}

export async function findOne(id) {
  const contact = await repo().findOneBy({ id });
  if (!contact) throw new HttpError(404, `Contact ${id} not found`);
  return contact;
}

export function create({ name, email }) {
  return save(new Contact(name, email)); // INSERT
}

export async function update(id, data) {
  const contact = await findOne(id);
  Object.assign(contact, data); // modificamos la entidad...
  return save(contact);         // ...y save() detecta que ya existe: UPDATE
}

export async function remove(id) {
  const contact = await findOne(id);
  await repo().remove(contact); // DELETE
}
```

Algunos detalles importantes:

* `repo` es una **función** y no una constante. Si escribiéramos `const repo = AppDataSource.getRepository(Contact)`, se ejecutaría al importar el archivo, antes de que `server.js` haya inicializado la base de datos.
* `save` captura el error de `UNIQUE` y lo convierte en un `HttpError` 409 (*Conflict*) con un mensaje entendible. Cualquier otro error se vuelve a lanzar.
* `findOne` lanza un 404 si el contacto no existe. Así no tenemos que comprobarlo en cada ruta.
* `update` primero busca el contacto, le copia los datos nuevos con `Object.assign` y lo guarda. Como el objeto ya tiene `id`, `save` hace un `UPDATE`.

## 2.8 Leer los contactos de la base de datos

Ahora sustituimos el array de prueba por el servicio. Modifica `src/contacts/contacts.web.js`:

```js
import { Router } from 'express';
import * as service from './contacts.service.js';

const router = Router();

router.get('/', async (req, res) => {
  res.render('contacts/index', {
    title: 'Contactos',
    contacts: await service.findAll(),
    message: undefined,
  });
});

export default router;
```

La función de la ruta ahora es `async` porque tiene que esperar (`await`) a que el servicio devuelva los contactos.

Si recargas `http://localhost:3000/contacts` verás *Todavía no hay contactos*, porque la tabla está vacía. Mientras no tengamos el formulario, inserta un par de contactos directamente en la base de datos:

```bash
sqlite3 contacts.sqlite "INSERT INTO contact (name, email) VALUES ('Ana', 'ana@example.com'), ('Luis', 'luis@example.com');"
```

Recarga la página y aparecerán.

Prueba ahora a insertar otra vez a Ana con el mismo email:

```bash
sqlite3 contacts.sqlite "INSERT INTO contact (name, email) VALUES ('Ana', 'ana@example.com');"
```

La base de datos lo rechaza con `UNIQUE constraint failed: contact.email`. Es exactamente el error que detecta `isUniqueViolation`.

## 2.9 Consultas más avanzadas

Con `find` y la opción `where` solo podemos buscar por igualdad. Para otras condiciones, TypeORM tiene *operadores* que se importan de `typeorm`: `Like`, `MoreThan`, `LessThan`, `In`, `IsNull`...

Por ejemplo, para buscar los contactos cuyo nombre empiece por un texto, podríamos añadir esta función al servicio:

```js
import { Like } from 'typeorm';

// SELECT * FROM contact WHERE name LIKE 'texto%' ORDER BY name
export function startsWith(texto) {
  return repo().find({
    where: { name: Like(`${texto}%`) },
    order: { name: 'ASC' },
  });
}
```

Para consultas todavía más complejas (con `GROUP BY`, `COUNT`, etc.) existe el **QueryBuilder**, que veremos en el capítulo de relaciones. Es el equivalente al `createQueryBuilder` de Doctrine.

> -hint-**Ejercicio**
>
> Crea una ruta `/contacts/empieza/:letra` que use la función `startsWith` y pinte la vista `contacts/index` con los contactos cuyo nombre empiece por esa letra. El parámetro se lee con `req.params.letra`.

Haz commit:

```bash
git add .
git commit -m "TypeORM: entidad Contact y servicio"
```

> -warning-**¿Subir contacts.sqlite?**
>
> En este proyecto el archivo `contacts.sqlite` se sube al repositorio para que tengáis datos de ejemplo. En un proyecto real la base de datos **no** se sube: se añadiría `contacts.sqlite` al `.gitignore`.

**Resumiendo:**

* La conexión se configura en `data-source.js` y se inicializa en `server.js` antes de arrancar el servidor.
* Una entidad es una clase más un `EntitySchema` con sus columnas, y hay que registrarla en `entities`.
* Con el repositorio (`getRepository`) hacemos todas las operaciones: `find`, `findOneBy`, `save`, `remove`.
* El acceso a datos lo encapsulamos en un servicio que lanza `HttpError` cuando algo va mal.
