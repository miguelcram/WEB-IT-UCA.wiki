# Descripción de Casos de Uso

Al entrar al portal web, cualquier usuario podrá visualizar la lista de proyectos aprobados de la convocatoria de la cartera en ese momento. Si el usuario tiene cuenta en la universidad, podrá identificarse en todo momento para acceder a las funcionalidades correspondientes según el rol que tenga, descritas a continuación.

## Caso de Uso: Solicitante

Un solicitante se identificará en el sistema y podrá presentar una propuesta de proyecto TI. El sistema permitirá:

- Rellenar un formulario de presentación del proyecto.
- Adjuntar los diferentes documentos necesarios para la correcta presentación del proyecto.

El sistema guardará la propuesta y la asignará a un promotor del área correspondiente para evaluar la viabilidad del proyecto.

**Consideraciones:**
- Los solicitantes deben saber que, una vez aprobados sus proyectos y asignados los recursos necesarios, el Rector será informado periódicamente sobre el cumplimiento de la planificación.
- El Rector tiene derecho a cancelar un proyecto si acumula pérdidas financieras. 
- La planificación de la cartera no variará salvo situaciones excepcionales, como cambios estratégicos o normativas que afecten a los proyectos.
- Si un proyecto es cancelado, el Consejo de Dirección podrá:
  - Poner en marcha el siguiente proyecto no financiado.
  - Reasignar los recursos a proyectos en ejecución.

---

## Caso de Uso: Promotor

El promotor se identificará en el sistema y podrá:

- Revisar las propuestas asignadas y estudiar su viabilidad.
- Decidir quién será el director del proyecto y notificarlo mediante correo electrónico.
- Ponerse en contacto con el solicitante y el director del proyecto para:
  - Concretar objetivos, riesgos, metas y demás aspectos estratégicos.
  - Seguir la configuración de la convocatoria actual de la cartera de proyectos.

**Flujo del proceso:**
1. Tras reunirse con el solicitante y el director del proyecto, el promotor enviará formalmente la propuesta al CIO solo si está seguro de las ventajas e inconvenientes del proyecto.
2. El promotor será el encargado de:
   - Defender los proyectos en la evaluación de valores estratégicos.
   - Solicitar reconsideraciones en los criterios de evaluación, evitando beneficiar únicamente su proyecto.
   - Proponer cambios generales en los criterios si es necesario.

---

## Caso de Uso: Miembro del OTP

Los miembros del OTP se identificarán en el sistema y podrán:

- Revisar propuestas delegadas por el CIO.
- Realizar una revisión exhaustiva en términos estratégicos, verificando:
  - Que la solicitud es correcta.
  - Que aporta argumentos adecuados para ser considerada estratégica.

**Consideraciones:**
- La OTP no considerará la conveniencia estratégica del proyecto; su enfoque será formal.
- Si detectan áreas de mejora, podrán asesorar al solicitante y al director del proyecto.
- Tras realizar correcciones, solicitarán al promotor remitir la propuesta al CIO.

**Funciones adicionales:**
- Crear una plantilla de evaluación con criterios estratégicos establecidos.
- Evaluar los proyectos y asignar puntuaciones para priorizar una lista.
- Proveer esta lista al Consejo de Dirección para asignar recursos según la prioridad.

---

## Caso de Uso: CIO

El CIO se identificará en el sistema y utilizará herramientas para:

- Priorizar proyectos alineados con los objetivos estratégicos de la universidad.
- Ajustar la planificación según los recursos humanos y económicos disponibles.

**Consideraciones:**
- El CIO no decidirá sobre la conveniencia de un nuevo proyecto, sino que lo incluirá en la cartera a la espera de la consideración del Consejo de Dirección.
- Evaluará todos los proyectos estratégicamente y confeccionará una lista priorizada en función del valor estratégico.

**Aprobación final:**
- El Rector o Director General aprobará la lista y asignará recursos a los proyectos seleccionados.

# Diagramas de Análisis del Sistema

Se han hecho los siguientes diagramas para el análisis del sistema

-[Módulos de la web] (https://github.com/miguelcram/WEB-IT-UCA/wiki/M%C3%B3dulos-de-la-web)
