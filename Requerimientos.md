# Requerimientos

Los siguientes requerimientos definen las funcionalidades y características de calidad establecidas para la primera versión de Connect-To.

## Requerimientos Funcionales

| Código | Requerimiento |
|---|---|
| RF-01 | El sistema debe permitir que los estudiantes creen una cuenta ingresando su información básica y académica. |
| RF-02 | El sistema debe permitir que los estudiantes monitores se registren proporcionando su información personal, académica, las materias en las que ofrecen monitoría y el soporte requerido para su validación. |
| RF-03 | El sistema debe permitir que un administrador revise la información y los soportes académicos proporcionados por un monitor y apruebe o rechace su registro. |
| RF-04 | El sistema debe impedir que un monitor publique disponibilidad o sea contratado mientras su estado de validación no sea aprobado. |
| RF-05 | El sistema debe permitir que los monitores registren y gestionen los horarios en los que tienen disponibilidad para realizar sesiones de monitoría. |
| RF-06 | El sistema debe permitir que los estudiantes busquen monitores disponibles filtrando por materia. |
| RF-07 | El sistema debe permitir que los estudiantes consulten la información de un monitor, incluyendo las materias que ofrece, su disponibilidad y las valoraciones recibidas. |
| RF-08 | El sistema debe permitir que un estudiante seleccione una fecha y hora disponible y agende una sesión con un monitor. |
| RF-09 | El sistema debe calcular el valor de la sesión de acuerdo con la tarifa establecida por el monitor. |
| RF-10 | El sistema debe permitir que el estudiante realice el pago correspondiente a la sesión antes de confirmar definitivamente la reserva. |
| RF-11 | El sistema debe registrar y confirmar la sesión cuando el pago sea aprobado, notificando al estudiante y al monitor. |
| RF-12 | El sistema debe permitir que los estudiantes consulten el historial de las sesiones de monitoría que han realizado. |
| RF-13 | El sistema debe permitir que, después de finalizar una sesión, el estudiante registre una valoración sobre el monitor. |
| RF-14 | El sistema debe utilizar las valoraciones recibidas para mostrar una calificación del monitor que pueda ser consultada por otros estudiantes. |

## Requerimientos No Funcionales

| Código | Requerimiento |
|---|---|
| RNF-01 | El sistema debe almacenar las contraseñas de los usuarios utilizando mecanismos de hash y nunca en texto plano. |
| RNF-02 | La comunicación entre la aplicación y el backend debe realizarse mediante HTTPS. |
| RNF-03 | El sistema no debe almacenar directamente los datos sensibles de pago en su propia base de datos; estos deben gestionarse mediante tokenización con la pasarela de pagos. |
| RNF-04 | El sistema debe limitar los intentos fallidos de inicio de sesión mediante un mecanismo de rate limiting. |
| RNF-05 | El sistema debe mantener un tiempo de respuesta inferior a 2 segundos bajo condiciones normales de carga. |
| RNF-06 | La aplicación debe mantener una disponibilidad mínima del 99 % mensual. |
| RNF-07 | El sistema debe contar con alertas automáticas cuando el servicio presente caídas o saturación. |
| RNF-08 | Ante errores del servidor, la aplicación debe mostrar mensajes claros al usuario y evitar que la aplicación se cierre inesperadamente. |