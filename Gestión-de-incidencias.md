#Gestión de incidencias#

##Creación de issues:## 
Para el repositorio de egc-sierrezuela1/decide, se ha nombrado a Francisco Javier Rodriguez como encargado de crear las incidencias. El proceso será el siguiente:
-El equipo de trabajo se reunirá de forma telemática para acordar qué incidencias se crearán
-Las incidencias serán creadas por Francisco inicialmente dentro de la columna “Propuestas de cambio”. El título de cada incidencia tendrá como límite 70 caracteres. La descripción entrará en más detalle sobre qué se hará y se escribirá en futuro simple impersonal.
-En caso de que algún miembro del equipo piense en una incidencia cuando no esté reunido con los demás miembros, este la creará en la columna “Propuestas de cambio” y notificará al grupo de forma telemática. En caso de que el equipo confirme que la tarea ha de realizarse, Francisco la moverá a “To do”.
-Una vez confirmada por el equipo, cada incidencia será movida a la columna “To do” por Francisco.
-Se seguirá el siguiente patrón para nombrar las incidencias:
	-Título: Descripción escueta de la tarea
	-Descripción: Descripción algo más detallada de la tarea
-Al crear la incidencia, Francisco también le asignará etiquetas. Existe un total de 4 tipos de etiquetas, las cuales hacen referencia al tipo, al origen, a la prioridad y a la localización de la tarea:
	- Tipo: Indica si la tarea trata de añadir una funcionalidad nueva, arreglar un bug o     redactar documentación.
		-Functionality: Indica que la tarea se trata de añadir una funcionalidad al proyecto. Al terminar la tarea, la web contará con contenido nuevo funcional.
		-Bug: Indica que la tarea es de arreglo de errores. Al terminar la tarea, el sistema no tendrá los bugs que causaron la creación de la misma.
		-Documentation: Indica que la tarea es redactar documentación. Al terminar la tarea, habrá al menos un nuevo documento creado que recoja la metodología a seguir o el progreso del proyecto.

	-Origen: Indica de dónde proviene la tarea. Debido a que el equipo está coordinado con otros equipos distintos, habrá dos posibles procedencias de las tareas.
		-Internal: La tarea proviene del equipo de trabajo que está desarrollando el proyecto en este repositorio.
		-External: La tarea surge de la necesidad de otro grupo de trabajo de que este equipo desarrolle código que complete una funcionalidad que ha sido desarrollada parcialmente en un repositorio externo.
	-Prioridad: Indica el nivel de urgencia que hay para completar la tarea. Una mayor urgencia indica que debe ser completada lo antes posible.
		-Urgent: Prioridad máxima. Cuanto antes se termine la tarea, mejor. Suele ser para tareas de las que dependen otras, sin las cuales no se puede avanzar.
		-Medium: No es de máxima prioridad, pero tampoco debería dejarse sin hacer durante mucho tiempo, ya que podría potencialmente convertirse en un problema si se dejase de lado.
		-Low: Mínima prioridad. Si no se hiciese esta tarea, no tendría mucho impacto en el desarrollo del proyecto.
	-Localización: Indica en qué parte del proyecto se va a trabajar para realizar la tarea.
		-Frontend: La tarea va a tener impactos visuales en el software, por lo que no hace falta tocar código interno en el proyecto.
		-Backend: La tarea va a tener impactos funcionales internos, por lo cual no será necesario tocar el frontend (a no ser que sea necesario añadir un botón o una tabla, o algo de índole parecida).
Tras nombrar y categorizar la incidencia, se pasará a estimarla en Zenhub. Se usará un sistema de puntuación de 1 a 10 puntos de historia para estimar el esfuerzo que conllevaría terminarla.
