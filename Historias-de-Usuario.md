# Historias de Usuario

Las siguientes historias de usuario describen las principales necesidades de los usuarios de Connect-To y permiten relacionar los requerimientos definidos con funcionalidades concretas del sistema.

## Resumen de Historias de Usuario

| Código | Nombre | Actor | Prioridad |
|---|---|---|---|
| HU-01 | Registro y validación de monitor | Monitor | Alta |
| HU-02 | Registro y búsqueda de monitores | Estudiante | Alta |
| HU-03 | Gestión de disponibilidad | Monitor | Alta |
| HU-04 | Agendamiento y pago | Estudiante | Alta |
| HU-05 | Historial de monitorías | Estudiante | Media |
| HU-06 | Valoración del monitor | Estudiante | Media |
| HU-07 | Seguridad de la plataforma | Usuario | Alta |
| HU-08 | Disponibilidad y rendimiento | Estudiante / Monitor | Media |

---

## HU-01 — Registro y validación de monitor

**Actor:** Monitor  
**Prioridad:** Alta

### Historia de usuario

Como estudiante monitor, quiero registrarme en Connect-To proporcionando mi información académica y los soportes requeridos, para ser validado y poder ofrecer sesiones de monitoría a otros estudiantes.

### Criterios de aceptación

- [ ] El formulario solicita nombre, correo institucional, materias que dicta e información académica requerida.
- [ ] El monitor debe adjuntar el soporte requerido para su validación.
- [ ] Al finalizar el registro, el monitor queda en estado **Pendiente**.
- [ ] Un administrador puede aprobar o rechazar la solicitud.
- [ ] Solo los monitores con estado **Aprobado** pueden ofrecer sesiones de monitoría.
- [ ] Si la solicitud es rechazada, el monitor recibe una notificación con el motivo.

### Definition of Done

- [ ] Cumple todos los criterios de aceptación.
- [ ] La funcionalidad está implementada en el entorno de pruebas.
- [ ] No presenta errores críticos.
- [ ] Está integrada al repositorio principal.
- [ ] Ha sido validada por el Product Owner.

### Subtareas técnicas

- [ ] Diseñar el formulario de registro del monitor.
- [ ] Crear el modelo de datos para la información académica.
- [ ] Implementar los estados Pendiente, Aprobado y Rechazado.
- [ ] Implementar la carga y almacenamiento seguro de documentos.
- [ ] Crear la funcionalidad administrativa para aprobar o rechazar monitores.
- [ ] Implementar las notificaciones de aprobación o rechazo.
- [ ] Realizar pruebas.

---

## HU-02 — Registro y búsqueda de monitores

**Actor:** Estudiante  
**Prioridad:** Alta

### Historia de usuario

Como estudiante, quiero registrarme y buscar monitores según la materia en la que necesito apoyo, para encontrar una opción adecuada para mi necesidad académica.

### Criterios de aceptación

- [ ] El estudiante puede crear una cuenta ingresando su información básica y académica.
- [ ] El estudiante puede buscar monitores por materia.
- [ ] Los resultados muestran únicamente monitores con estado **Aprobado**.
- [ ] El estudiante puede consultar el perfil del monitor.
- [ ] El perfil muestra las materias ofrecidas por el monitor.
- [ ] El perfil muestra la disponibilidad del monitor.
- [ ] El perfil muestra la calificación y las valoraciones recibidas.
- [ ] Si no existen monitores para la materia seleccionada, el sistema muestra un mensaje informativo.

### Definition of Done

- [ ] Cumple todos los criterios de aceptación.
- [ ] La búsqueda por materia funciona correctamente.
- [ ] La información del monitor se muestra correctamente.
- [ ] No presenta errores críticos.
- [ ] Está integrada al repositorio principal.
- [ ] Ha sido validada por el Product Owner.

### Subtareas técnicas

- [ ] Crear el formulario de registro del estudiante.
- [ ] Implementar el registro del estudiante en la base de datos.
- [ ] Crear la funcionalidad de búsqueda de monitores.
- [ ] Implementar el filtro por materia.
- [ ] Diseñar la interfaz de resultados.
- [ ] Crear la vista del perfil del monitor.
- [ ] Mostrar calificación y valoraciones.
- [ ] Realizar pruebas.

---

## HU-03 — Gestión de disponibilidad

**Actor:** Monitor  
**Prioridad:** Alta

### Historia de usuario

Como monitor aprobado, quiero registrar y administrar los horarios en los que estoy disponible, para que los estudiantes puedan agendar monitorías únicamente en horarios que puedo atender.

### Criterios de aceptación

- [ ] Solo un monitor aprobado puede registrar disponibilidad.
- [ ] El monitor puede registrar fechas y horarios disponibles.
- [ ] El monitor puede modificar horarios que aún no hayan sido reservados.
- [ ] El monitor puede eliminar horarios que aún no hayan sido reservados.
- [ ] Los estudiantes únicamente pueden seleccionar horarios disponibles.
- [ ] Cuando un horario es reservado, deja de aparecer como disponible para otros estudiantes.

### Definition of Done

- [ ] Cumple todos los criterios de aceptación.
- [ ] La disponibilidad se almacena correctamente.
- [ ] Los horarios reservados no pueden ser seleccionados nuevamente.
- [ ] No presenta errores críticos.
- [ ] Está integrada al repositorio principal.
- [ ] Ha sido validada por el Product Owner.

### Subtareas técnicas

- [ ] Crear el modelo de disponibilidad.
- [ ] Crear la interfaz para registrar horarios.
- [ ] Implementar creación, modificación y eliminación de disponibilidad.
- [ ] Implementar validación de horarios reservados.
- [ ] Conectar la disponibilidad con el buscador de monitores.
- [ ] Realizar pruebas.

---

## HU-04 — Agendamiento y pago

**Actor:** Estudiante  
**Prioridad:** Alta

### Historia de usuario

Como estudiante, quiero seleccionar un horario disponible, agendar una sesión y realizar el pago, para asegurar mi reserva con el monitor seleccionado.

### Criterios de aceptación

- [ ] El estudiante puede seleccionar una fecha y hora disponible del monitor.
- [ ] El sistema calcula el valor de la sesión según la tarifa establecida por el monitor.
- [ ] El estudiante debe realizar el pago antes de que la reserva quede confirmada.
- [ ] Si el pago es aprobado, la sesión queda registrada como confirmada.
- [ ] El horario reservado deja de aparecer como disponible.
- [ ] El estudiante recibe una confirmación de la reserva.
- [ ] El monitor recibe una confirmación de la reserva.
- [ ] Si el pago no es aprobado, la sesión no debe quedar confirmada.

### Definition of Done

- [ ] Cumple todos los criterios de aceptación.
- [ ] El agendamiento funciona correctamente.
- [ ] El pago está integrado con la reserva.
- [ ] No se generan reservas duplicadas.
- [ ] No presenta errores críticos.
- [ ] Está integrada al repositorio principal.
- [ ] Ha sido validada por el Product Owner.

### Subtareas técnicas

- [ ] Crear el modelo de sesión o reserva.
- [ ] Implementar el agendamiento.
- [ ] Implementar el cálculo de la tarifa.
- [ ] Integrar la pasarela de pagos.
- [ ] Implementar los estados de la reserva.
- [ ] Bloquear el horario después de una reserva confirmada.
- [ ] Implementar notificaciones.
- [ ] Realizar pruebas.

---

## HU-05 — Historial de monitorías

**Actor:** Estudiante  
**Prioridad:** Media

### Historia de usuario

Como estudiante, quiero consultar el historial de mis monitorías, para llevar un registro de las sesiones que he realizado.

### Criterios de aceptación

- [ ] El estudiante puede acceder a una sección de historial.
- [ ] El historial muestra únicamente las sesiones asociadas a su cuenta.
- [ ] Cada registro muestra el monitor de la sesión.
- [ ] Cada registro muestra la materia.
- [ ] Cada registro muestra la fecha de la sesión.
- [ ] Cada registro muestra el estado de la sesión.
- [ ] Un estudiante no puede consultar el historial de otro usuario.

### Definition of Done

- [ ] Cumple todos los criterios de aceptación.
- [ ] El historial muestra correctamente las sesiones del usuario.
- [ ] La información está protegida por usuario.
- [ ] No presenta errores críticos.
- [ ] Está integrada al repositorio principal.
- [ ] Ha sido validada por el Product Owner.

### Subtareas técnicas

- [ ] Crear la consulta del historial por estudiante.
- [ ] Diseñar la interfaz del historial.
- [ ] Mostrar la información principal de cada sesión.
- [ ] Implementar controles de acceso.
- [ ] Realizar pruebas.

---

## HU-06 — Valoración del monitor

**Actor:** Estudiante  
**Prioridad:** Media

### Historia de usuario

Como estudiante, quiero valorar al monitor después de finalizar una sesión, para compartir mi experiencia y ayudar a otros estudiantes a elegir un monitor.

### Criterios de aceptación

- [ ] Solo una sesión finalizada puede ser valorada.
- [ ] El estudiante únicamente puede valorar monitores con quienes haya realizado una sesión.
- [ ] Cada sesión puede recibir una sola valoración por parte del estudiante.
- [ ] La valoración queda asociada al monitor correspondiente.
- [ ] El sistema actualiza la calificación del monitor después de recibir una nueva valoración.
- [ ] Otros estudiantes pueden consultar la calificación del monitor desde su perfil.

### Definition of Done

- [ ] Cumple todos los criterios de aceptación.
- [ ] La valoración queda registrada correctamente.
- [ ] No se permiten valoraciones duplicadas para una misma sesión.
- [ ] La calificación del monitor se actualiza correctamente.
- [ ] No presenta errores críticos.
- [ ] Está integrada al repositorio principal.
- [ ] Ha sido validada por el Product Owner.

### Subtareas técnicas

- [ ] Crear el modelo de valoración.
- [ ] Asociar la valoración con estudiante, monitor y sesión.
- [ ] Crear el formulario de valoración.
- [ ] Implementar la validación de sesión finalizada.
- [ ] Implementar el cálculo de la calificación del monitor.
- [ ] Mostrar la calificación en el perfil del monitor.
- [ ] Realizar pruebas.

---

## HU-07 — Seguridad de la plataforma

**Actor:** Usuario  
**Prioridad:** Alta

### Historia de usuario

Como usuario de Connect-To, quiero que mis credenciales y datos relacionados con el pago estén protegidos, para utilizar la plataforma de manera segura.

### Criterios de aceptación

- [ ] Las contraseñas se almacenan utilizando mecanismos de hash y nunca en texto plano.
- [ ] La comunicación entre la aplicación y el backend utiliza HTTPS.
- [ ] Los datos sensibles de pago no se almacenan directamente en la base de datos de Connect-To.
- [ ] Los datos de pago son gestionados mediante tokenización con la pasarela de pagos.
- [ ] Los intentos fallidos de inicio de sesión son limitados mediante rate limiting.

### Definition of Done

- [ ] Cumple todos los criterios de aceptación.
- [ ] Las contraseñas se almacenan de forma segura.
- [ ] La comunicación utiliza HTTPS.
- [ ] Los datos sensibles de pago no se almacenan directamente.
- [ ] No presenta vulnerabilidades críticas identificadas en las pruebas realizadas.
- [ ] Ha sido validada por el Product Owner.

### Subtareas técnicas

- [ ] Configurar hashing de contraseñas.
- [ ] Configurar HTTPS.
- [ ] Integrar la tokenización de pagos.
- [ ] Implementar rate limiting.
- [ ] Realizar pruebas básicas de seguridad.

---

## HU-08 — Disponibilidad y rendimiento

**Actor:** Estudiante / Monitor  
**Prioridad:** Media

### Historia de usuario

Como usuario de Connect-To, quiero que la plataforma permanezca disponible y responda adecuadamente, especialmente en momentos de alta demanda, para poder utilizar sus funciones sin interrupciones.

### Criterios de aceptación

- [ ] El sistema mantiene un tiempo de respuesta inferior a 2 segundos bajo condiciones normales de carga.
- [ ] La disponibilidad del servicio es de al menos 99 % mensual.
- [ ] Existen alertas automáticas cuando el servicio presenta caídas o saturación.
- [ ] Ante errores del servidor, la aplicación muestra mensajes claros al usuario.
- [ ] Un error del servidor no debe provocar el cierre inesperado de la aplicación.

### Definition of Done

- [ ] Cumple todos los criterios de aceptación.
- [ ] Se realizan pruebas de rendimiento.
- [ ] El manejo de errores está implementado.
- [ ] El sistema de monitoreo está configurado.
- [ ] No presenta errores críticos.
- [ ] Ha sido validada por el Product Owner.

### Subtareas técnicas

- [ ] Configurar monitoreo y alertas.
- [ ] Implementar manejo centralizado de errores.
- [ ] Realizar pruebas de carga.
- [ ] Revisar tiempos de respuesta.
- [ ] Definir una estrategia básica de escalamiento.