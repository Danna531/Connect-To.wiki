# Arquitectura de la solución

Connect-To utilizará una arquitectura cliente-servidor dividida en tres partes principales: frontend, backend y base de datos.

## Frontend

El frontend será la parte visual de la aplicación con la que interactúan los estudiantes, monitores y administradores.

Se desarrollará utilizando:

- React
- Vite

Desde el frontend los usuarios podrán registrarse, iniciar sesión, buscar monitores, consultar perfiles, agendar sesiones, realizar pagos, consultar su historial y realizar valoraciones.

## Backend

El backend será responsable de procesar la información y aplicar las reglas de negocio de Connect-To.

Se desarrollará utilizando:

- Node.js
- Express

El backend permitirá gestionar:

- Usuarios y autenticación.
- Validación de monitores.
- Materias.
- Disponibilidad.
- Reservas.
- Pagos.
- Valoraciones.
- Notificaciones.

## Base de datos

La información del sistema será almacenada en PostgreSQL.

Para conectar el backend con la base de datos se utilizará Prisma.

La base de datos almacenará información relacionada con usuarios, estudiantes, monitores, materias, disponibilidad, reservas, pagos, valoraciones y notificaciones.

## Tecnologías

| Componente | Tecnología |
|---|---|
| Frontend | React + Vite |
| Backend | Node.js + Express |
| Base de datos | PostgreSQL |
| ORM | Prisma |
| Autenticación | JWT |
| Contraseñas | bcrypt |
| Comunicación | API REST |
| Control de versiones | Git + GitHub |

## Comunicación del sistema

La comunicación general de Connect-To funcionará de la siguiente manera:

**Usuario → Frontend → Backend → Base de datos**

El frontend enviará solicitudes al backend mediante una API REST. El backend procesará las solicitudes, aplicará las reglas de negocio y consultará o modificará la información almacenada en la base de datos.