# Decide-part-sierrezuela-1
* grupo: 1
* Curso escolar: 2021/2022
* Asignatura: Evolución y Gestión de la Configuración.

## Miembros del grupo
| Miembros | Implicacion |
| ------------- | ------------- |
| [Danko, Siamion](https://github.com/siadan)  | Contenido de la celda  |
| [Figueroa Gómez, Servando](https://github.com/Servandofg12)  | Contenido de la celda  |
| [Ramos Arrondo, Javier](https://github.com/javramarr1)  | Contenido de la celda  |
| [Rodríguez Elena, Francisco Javier](https://github.com/FranciscoJRE14)  | Contenido de la celda  |

## Enlaces de interés:
* [repositorio de código](https://github.com/egc-sierrezuela1/decide)
* [sistema desplegado](https://egc-sierrezuela1.herokuapp.com/)

## Indicadores del proyecto
| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Incremento |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| [Danko, Siamion](https://github.com/siadan) | HH  | XX  | YY  | ZZ  | II  | Descripción breve  |
| [Figueroa Gómez, Servando](https://github.com/Servandofg12)  | HH  | XX  | YY  | ZZ  | II  | Descripción breve  |
| [Ramos Arrondo, Javier](https://github.com/javramarr1) | HH  | XX  | YY  | ZZ  | II  | Descripción breve  |
| [Rodríguez Elena, Francisco Javier](https://github.com/FranciscoJRE14) | HH  | XX  | YY  | ZZ  | II  | Descripción breve  |

## Integración con otros equipos
* [Decide-part-sierrezuela-3](https://github.com/egc-sierrezuela-3/decide): 

## Resumen ejecutivo

## Descripción del sistema
El sistema decide es una plataforma de voto educativa que se utiliza en esta asignatura y se caracteriza por la cantidad de módulos que intervienen en su funcionamiento. Estos permiten que exista la posibilidad de que diferentes grupos de trabajo puedan compenetrarse y trabajar a la par para poder crear un proyecto software que proporcione como resultado una aplicación funcional y con capacidad de navegación a través de ella para dar uso a esas funcionalidades.
Como acabamos de mencionar, decide cuenta con un alto número de módulos al estar desarrollada a partir del framework de Django que se complementan para que cada uno de ellos cumplan una única función en el sistema y sobre los que se pueda trabajar de manera independiente. Los distintos módulos que componen la arquitectura del sistema son los siguientes, más adelante explicaremos la relación que poseen entre ellos:
* El módulo base únicamente posee funcionalidades comunes sobre el sistema, que sirven de apoyo para el desarrollo en los distintos módulos.
* Authentication, como bien indica su nombre, sirve para la autenticación mediante usuario y contraseña de los votantes para poder acceder a la pantalla en la que se realiza la votación.
* En el módulo census se almacena la relación entre votaciones y votantes, es decir, se nos indica qué persona puede acceder a cada votación para emitir su voto. Si una persona intenta acceder a una votación pero no se encuentra registrada en el censo, la aplicación no permitirá que vote.
* El módulo voting es aquel en el que se almacenan las votaciones que se realizan. La votación la conforman una descripción, las fechas de inicio y de final, que se asignan automáticamente una vez se abre o se cierra la votación, el auth que consiste en la url de la página y que se toma como referencia para crear una clave pública, y las propias preguntas pertenecientes a la votación. Estas preguntas contienen a su vez las posibles opciones de respuesta junto a un número identificador. Cabe destacar que el módulo de la votación está preparado para que se puedan realizar numerosos incrementos a partir de él, ya que se pueden variar las votaciones en tipo (elección múltiple, varias preguntas), como en la ponderación para los resultados(recuento por peso, aplicación de distintas leyes de conteo).
* Booth, o cabina de votación, es la pantalla en la que entra el usuario para acceder a una votación en curso, y así poder proceder a votar.
Esos votos emitidos se almacenan en el módulo store, que mediante un proceso de cifrado, los guarda a la espera que se finalice la votación y se pase a hacer un recuento.


## Visión global del proceso de desarrollo

## Entorno de desarrollo

## Ejercicio de propuesta de cambio

## Conclusiones y trabajo futuro