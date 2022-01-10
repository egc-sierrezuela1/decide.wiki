# Creación de issues:

Para el repositorio de egc-sierrezuela/decide, el encargado de crear las incidencias sera el Project Manager de cada equipo.

## El proceso será el siguiente:

- El equipo de trabajo se reunirá de forma telemática para acordar qué incidencias se crearán.

- Las incidencias serán creadas por el Project Manager inicialmente dentro de la columna “Propuestas de cambio”. El título de cada incidencia tendrá como límite 70 caracteres. La descripción entrará en más detalle sobre qué se hará y se escribirá en futuro simple impersonal.

## Tablero Kanban
- En caso de que algún miembro del equipo piense en una incidencia cuando no esté reunido con los demás miembros, este la creará en la columna “Propuestas de cambio” y notificará al grupo de forma telemática. En caso de que el equipo confirme que la tarea ha de realizarse, el Project Manager  la moverá a “To do”.

- Las incidencias se colocarán en la columna To-do del proyecto de Github, y cuando el miembro al que corresponde la tarea vaya a empezar a realizarla, moverá la tarjeta de la incidencia a la columna In Progress. Al acabarla, la colocará en la columna Revisión.

## Se seguirá el siguiente patrón para nombrar las incidencias:

- Título: Descripción escueta de la tarea

- Descripción: Descripción algo más detallada de la tarea 

## Etiquetas

Al crear la incidencia, el project manager  también le asignará etiquetas. Existe un total de 4 tipos de etiquetas, las cuales hacen referencia al tipo, al origen, a la prioridad y a la localización de la tarea:

- Tipo: Indica si la tarea trata de añadir una funcionalidad nueva, arreglar un bug o redactar documentación.
    - Functionality: Indica que la tarea se trata de añadir una funcionalidad al proyecto. Al terminar la tarea, la web contará con contenido nuevo funcional.
    - Bug: Indica que la tarea es de arreglo de errores. Al terminar la tarea, el sistema no tendrá los bugs que causaron la creación de la misma.
    - Documentation: Indica que la tarea es redactar documentación. Al terminar la tarea, habrá al menos un nuevo documento creado que recoja la metodología a seguir o el progreso del proyecto.

- Origen: Indica de dónde proviene la tarea. Debido a que el equipo está coordinado con otros equipos distintos, habrá dos posibles procedencias de las tareas.
    - Internal: La tarea proviene del equipo de trabajo que está desarrollando el proyecto en este repositorio.
    - External: La tarea surge de la necesidad de otro grupo de trabajo de que este equipo desarrolle código que complete una funcionalidad que ha sido desarrollada parcialmente en un repositorio externo.  
- Prioridad: Indica el nivel de urgencia que hay para completar la tarea. Una mayor urgencia indica que debe ser completada lo antes posible. 
    - Urgent: Prioridad máxima. Cuanto antes se termine la tarea, mejor. Suele ser para tareas de las que dependen otras, sin las cuales no se puede avanzar. 
    - Medium: No es de máxima prioridad, pero tampoco debería dejarse sin hacer durante mucho tiempo, ya que podría potencialmente convertirse en un problema si se dejase de lado. 
    - Low: Mínima prioridad. Si no se hiciese esta tarea, no tendría mucho impacto en el desarrollo del proyecto. 
- Localización: Indica en qué parte del proyecto se va a trabajar para realizar la tarea. 
    - Frontend: La tarea va a tener impactos visuales en el software, por lo que no hace falta tocar código interno en el proyecto. 
    - Backend: La tarea va a tener impactos funcionales internos, por lo cual no será necesario tocar el frontend (a no ser que sea necesario añadir un botón o una tabla, o algo de índole parecida). 

## Cierre de incidencias
- En caso de que una tarea sea abandonada por uno de los miembros, este deberá notificarlo al grupo. Si ningún otro miembro decide abordar esa tarea, ésta se eliminará de la columna en la que se encuentre. En caso de que otro miembro decida terminar la tarea, se cambiará la asignación en la Incidencia a ese nuevo miembro.

- Al acabar una tarea de documentación, el miembro del equipo que la haya realizado notificará al grupo telemáticamente. Tras esto, un miembro del grupo que no haya trabajado en esa tarea deberá revisar lo antes posible, y en dicha revisión se comprobará que la   documentación del compañero sea correcta y no provoque errores. El revisor moverá la incidencia a la columna “Done” y se dará por concluida la tarea. En caso de que no guste adecuadamente, este informará al miembro del grupo correspondiente a la tarea realizada y la moverá a “To do” para que se repita el proceso desde el principio.

- Al crear una pull request , se avisará al grupo telemáticamente sobre la creación de esta y un miembro entrara en esa pull request y se asignará como revisor y comprobará  que el funcionamiento del sistema al añadir el código del compañero sea correcto y no provoque errores. Para convertirse en el revisor de la tarea, deberá acceder pull request dentro del proyecto de github y apuntarse como revisor. Una vez comprobado e integrado el cambio, el revisor moverá la incidencia a la columna “Done” y se dará por concluida la tarea asociada a esa pull request. El revisor entonces cerrará la tarea y mergeará el pull request. En caso de que no funcione adecuadamente, este informará al miembro del grupo correspondiente a la tarea realizada y la moverá a “To do” para que se repita el proceso desde el principio.

- Si la issue es de documentación, la revisión consistirá en leer el documento generado y aprobarlo verbalmente. Tras esto, la tarea será cerrada por el revisor tras ser movida a la columna “Done”.