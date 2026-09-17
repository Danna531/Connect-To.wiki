# Diagramas de la solución

Esta sección reúne los principales diagramas utilizados para representar el funcionamiento, los actores y la estructura de datos de Connect-To.

---

## 1. Diagrama de contexto

El diagrama de contexto representa a Connect-To como el sistema central y muestra las entidades externas que interactúan con la plataforma y la información que intercambian con ella.

### Entidades externas

- **Estudiante:** se registra, busca monitores, agenda y paga sesiones y realiza valoraciones. Recibe información de los monitores, disponibilidad, confirmaciones e historial de monitorías.
- **Monitor:** proporciona información de registro, documentos académicos, materias, disponibilidad y tarifa. Recibe el estado de validación, reservas y notificaciones.
- **Administrador:** revisa las solicitudes de los monitores y aprueba o rechaza su validación.
- **Pasarela de pagos:** procesa las solicitudes de pago y comunica a Connect-To si una transacción fue aprobada o rechazada.

### Diagrama

> Insertar aquí el Diagrama de Contexto de Connect-To.

---

## 2. Diagrama Entidad–Relación

El diagrama Entidad–Relación representa las principales entidades que conforman la información de Connect-To y las relaciones existentes entre ellas.

Entre las entidades principales del sistema se encuentran los usuarios, estudiantes, monitores, materias, disponibilidad, sesiones, pagos y valoraciones.

> Insertar aquí el Diagrama Entidad–Relación del proyecto.

---

## 3. Modelo relacional

El modelo relacional representa la estructura lógica de la base de datos de Connect-To, incluyendo las tablas, atributos, claves primarias, claves foráneas y relaciones necesarias para almacenar la información del sistema.

> Insertar aquí el Modelo Relacional de Connect-To.