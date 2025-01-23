# Proyecto Java: Plan de Proyecto
## Descripción
La Universidad de Cádiz quiere gestionar de manera eficiente y alineada con la estrategia institucional todos los proyectos tecnológicos que se llevan a cabo en la universidad. La solución propuesta consiste en el desarrollo de un sistema web para la gestión anual de la cartera de proyectos TI en la Universidad de Cádiz.


## Roadmap del Proyecto
El siguiente es el roadmap que marca los hitos y plazos del proyecto:

| **Fecha**           | **Hito**                                      | **Descripción** |
|---------------------|-----------------------------------------------|-----------------|
| 17 de Octubre, 2024 | Entrega de Plan de proyecto                           | Inicio de la planificación, asignación de roles, y configuración del entorno. |
| 28 de Diciembre, 2024| Creación de proyectos y primeras clases        | Inicio de la implementación del proyecto y creación de las primeras clases y de la base de datos |
| 9 de Enero, 2025| Entrega del proyecto y defensa obligatoria        | Entrega final |



## Periodicidad de las Reuniones
- Las reuniones regulares de equipo se realizarán de manera semanal:
Estas reuniones consistirán en una breve puesta en común, actualización de cambios al proyecto, redactar conclusiones en esta misma wiki

- Las revisiones del proyecto se realizarán cada dos semanas:
El objetivo de estas reuniones consiste en poner en común entre todo el equipo problemas sobre el proyecto e inconvenientes.

- Todas las reuniones virtuales se realizaran a través de Discord:
Las reuniones semanales se realizan de manera presencial en clase de practicas. Cualquier comunicación diaria se hará a través del chat de Discord o bien, a través de un grupo de WhatsApp con los integrantes del grupo.

## Acuerdos de Gestión del Trabajo en Grupo y Resolución de Conflictos
Para la gestión del trabajo en equipo, se seguirán los siguientes acuerdos:

- Comunicación:
Cualquier decisión importante deberá ser documentada en GitHub Issues o Wiki.

- Metodología de trabajo:
Se utilizará la metodología Scrum, con sprints de una semana.
Las tareas se organizarán mediante GitHub Projects.

- Resolución de Conflictos:
Los conflictos se tratarán primero en las reuniones de equipo. Si no se resuelve, el Project Manager tomará la decisión final.
Si un conflicto afecta al progreso del proyecto, se solicitará la intervención de un mediador externo.


##  Definición del DONE:
La definición de "DONE" (DoD - Definition of Done) establece los criterios necesarios para considerar que una funcionalidad, tarea o entrega del proyecto está completamente finalizada y lista para su entrega. 

## 1. Desarrollo
- El código está completamente implementado según los requisitos establecidos.
- Se han aplicado las mejores prácticas de programación (estructura, legibilidad y adherencia al estándar de codificación).
- La solución ha pasado las revisiones de código por pares (Code Review).

## 2. Pruebas
- Se han implementado pruebas unitarias para todas las funcionalidades clave, con una cobertura mínima del *80%* del código.
- Las pruebas unitarias, de integración y de extremo a extremo (E2E) se han ejecutado con éxito.
- No hay errores críticos ni bloqueantes detectados en los tests.

## 3. Calidad del Código
- El análisis de *SonarQube* indica:
  - *Sin bugs críticos ni vulnerabilidades de seguridad.*
  - *Debt Ratio* dentro de los límites definidos (<5%).
  - Cumplimiento de estándares de calidad y mantenimiento.
- El código ha sido formateado siguiendo las reglas definidas en *Spotless*.

## 4. Documentación
- La funcionalidad está documentada en:
  - *Wiki del proyecto*, explicando la lógica y el propósito de la funcionalidad.
  - *JavaDocs*, para todas las clases y métodos públicos.
- Se han actualizado diagramas (como UML y BPMN) y cualquier documentación técnica afectada por el cambio.

## 5. Integración
- Los cambios han sido integrados exitosamente en la rama principal sin conflictos.
- Los pipelines de CI/CD (incluyendo compilación, pruebas y análisis estático) se han completado correctamente.
- El despliegue en entornos de pruebas o producción ha sido validado.

## 6. Validación
- La funcionalidad ha sido aprobada por el Product Owner o los stakeholders relevantes.
- Cumple con las expectativas del usuario final, de acuerdo con los criterios de aceptación definidos.

## 7. Entrega
- El artefacto generado está listo para ser desplegado en el entorno de producción.
- El código y sus dependencias están versionados en el repositorio correspondiente.

---


## Herramientas Seleccionadas:
Las herramientas que se utilizarán durante el desarrollo del proyecto son:

    Gestión de Repositorio: GitHub
    Gestión de Tareas: GitHub Projects
    Comunicación: Discord, WhatsApp
    Control de Versiones: Git
    CI/CD: GitHub Actions
    Modelado y Prototipado: MIRO para el modelado y BALSAMIC para los bozetos/mocaps
    Entorno de Desarrollo: Visual Studio Code    
    Framework: Spring Framework 6 para el backend, Vaadin24 para el frontend
    Pruebas: JUnit


## Requisitos de Tecnología
- Java 17/21
- Spring Framework 6
- Vaadin 24

