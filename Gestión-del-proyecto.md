# Gestión del proyecto

Connect-To utiliza GitHub como repositorio principal para centralizar el código fuente, la documentación y el seguimiento de las actividades del proyecto.

GitHub Projects se utilizará para organizar las historias de usuario y visualizar su avance durante las diferentes etapas del desarrollo.

## Roles del equipo

| Integrante | Rol | Responsabilidad |
|---|---|---|
| Danna Chacón | Product Owner | Priorizar las necesidades del producto, revisar las historias de usuario y validar los entregables. |
| Miguel Ovalle | Scrum Master | Apoyar la organización del equipo, facilitar el proceso de trabajo y realizar seguimiento a las actividades. |
| Juan Calderón | Scrum Master | Apoyar la organización del equipo, facilitar el proceso de trabajo y realizar seguimiento a las actividades. |
| Martín Rodríguez | Equipo de Desarrollo | Participar en el diseño, construcción, integración y pruebas de la solución. |

## Gestión de las Historias de Usuario

Cada historia de usuario será registrada como un Issue dentro del repositorio.

Cada Issue debe incluir:

- Código y nombre de la historia.
- Actor.
- Prioridad.
- Historia de usuario.
- Criterios de aceptación.
- Definition of Done.
- Subtareas técnicas.
- Responsable.

## Flujo de trabajo

Las historias de usuario seguirán el siguiente flujo:

**Backlog → READY → In Progress → Review / Testing → Done**

### Backlog

La historia ha sido identificada, pero todavía se encuentra pendiente de revisión o aprobación.

### READY

La historia ha sido revisada y aprobada por el Product Owner y se encuentra disponible para iniciar su desarrollo.

### In Progress

La historia se encuentra actualmente en desarrollo.

### Review / Testing

La implementación ha sido desarrollada y se encuentra en proceso de revisión y pruebas para verificar el cumplimiento de los criterios de aceptación.

### Done

La historia cumple sus criterios de aceptación y su Definition of Done y se considera terminada.

## Aprobación de Historias de Usuario

Todas las historias de usuario comienzan en el estado **Backlog**.

El Product Owner revisa cada historia y verifica que:

- La necesidad esté claramente definida.
- Los criterios de aceptación sean verificables.
- La prioridad sea coherente.
- La historia corresponda con los objetivos de Connect-To.

Cuando la historia es aprobada, se registra la aprobación dentro del Issue y la historia pasa al estado **READY**.

## Convención de nombres para los Issues

Los Issues correspondientes a las historias de usuario utilizarán la siguiente estructura:

- `[HU-01] Registro y validación de monitor`
- `[HU-02] Registro y búsqueda de monitores`
- `[HU-03] Gestión de disponibilidad`
- `[HU-04] Agendamiento y pago`
- `[HU-05] Historial de monitorías`
- `[HU-06] Valoración del monitor`
- `[HU-07] Seguridad de la plataforma`
- `[HU-08] Disponibilidad y rendimiento`

## Seguimiento del proyecto

GitHub Projects permitirá visualizar el estado de cada historia de usuario y realizar seguimiento al avance del proyecto durante las etapas de análisis, desarrollo, revisión y pruebas.

A medida que una historia avance, su estado será actualizado dentro del tablero hasta alcanzar la etapa **Done**.