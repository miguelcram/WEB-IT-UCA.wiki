# Requisitos del Sistema

## Gestión de Propuestas de Proyectos TI

- El sistema debe permitir a los interesados (usuarios de la Universidad) enviar solicitudes de proyectos tecnológicos.
- El sistema debe permitir a los promotores avalar o rechazar las propuestas presentadas.
- Cada solicitud debe poder ser asociada a un estado (p. ej., "En revisión", "Aprobada", "Rechazada").
- Notificación automática de cambios de estado de las solicitudes a los interesados a través de email y/o notificaciones internas del sistema.

## Notificaciones

- El sistema debe enviar notificaciones automáticas a los usuarios cuando:
  - Se presenta una nueva solicitud.
  - Hay cambios en el estado de una solicitud.
  - Un proyecto es admitido, modificado o cancelado.

## Consulta de la Cartera de Proyectos

- El sistema debe proporcionar una interfaz pública para que cualquier usuario de la universidad consulte la cartera actual de proyectos TI.
- Los usuarios deben poder ver el estado de cada proyecto registrado (ej., "En ejecución", "Finalizado", "Cancelado").

## Back-office para el CIO y la OTP

- El sistema debe permitir al CIO (Chief Information Officer) valorar y priorizar los proyectos en función de:
  - Alineación estratégica con los objetivos de la Universidad.
  - Oportunidad estratégica.
  - Disponibilidad de recursos (humanos y económicos).
- El sistema debe proporcionar al CIO herramientas de priorización y seguimiento del estado de cada proyecto (iniciación, planificación, ejecución, finalización).
- La Oficina Técnica de Proyectos (OTP) debe poder:
  - Valorar la idoneidad técnica de las propuestas.
  - Utilizar rúbricas parametrizables para evaluar las alternativas tecnológicas.
  - Estimar los recursos necesarios para los proyectos.

## Gestión de Avance de Proyectos

- El sistema debe permitir gestionar y actualizar el grado de avance de cada proyecto.
- Debe ser posible registrar hitos, fechas clave y tareas cumplidas.
- Debe haber funcionalidades para subir documentos relacionados con los proyectos (planificaciones, informes, etc.).

## Roles y Permisos

- El sistema debe definir roles de usuario (e.g., Solicitante, Promotor, CIO, miembro de OTP) y gestionar accesos según estos roles.
- Los solicitantes solo deben poder crear y consultar sus propias solicitudes.
- Los promotores deben poder gestionar las solicitudes de los proyectos que avalan.
- El CIO y los miembros de la OTP deben tener permisos para gestionar la valoración y el seguimiento de todos los proyectos.

---

# Requisitos No Funcionales

## Rendimiento

- El sistema debe soportar múltiples usuarios accediendo simultáneamente sin afectar su rendimiento ni la seguridad de los datos.
- El tiempo de respuesta para la carga de las páginas debe ser inferior a 3 segundos.

## Escalabilidad

- El sistema debe ser capaz de manejar un crecimiento en el número de solicitudes sin que su rendimiento se degrade.

## Disponibilidad

- El sistema debe estar disponible al menos el 99 % del tiempo, con posibles tiempos de mantenimiento programados fuera de horas laborables.

## Seguridad

- Debe haber control de acceso basado en roles (RBAC), asegurando que los usuarios solo puedan acceder a las funciones permitidas para su rol.
- Los datos sensibles deben estar protegidos mediante encriptación.
- El sistema debe cumplir con las normativas de protección de datos vigentes (Ley RGPD Europea).

## Usabilidad

- El sistema debe ser intuitivo y fácil de usar para usuarios con distintos niveles de conocimientos informáticos y tecnológicos.
- Debe tener un diseño web responsive para que se pueda acceder desde diferentes tipos de dispositivos móviles y de escritorio.

## Mantenimiento

- El sistema debe ser fácilmente mantenible, con una arquitectura modular que permita actualizaciones y mejoras sin afectar su funcionamiento general.

## Interoperabilidad

- El sistema debe ser capaz de integrarse con otros sistemas de la Universidad de Cádiz, como los sistemas de gestión académica o financiera, a través de APIs.

## Auditabilidad

- Todas las acciones relevantes en el sistema (por ejemplo, la aprobación o rechazo de proyectos) deben ser registradas en hojas de auditoría accesibles solo para administradores autorizados.

## Soporte Multilenguaje

- El sistema debe soportar múltiples idiomas (español e inglés principalmente), si es necesario para cumplir con los requisitos de los usuarios de la universidad.
