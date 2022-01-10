# Decide-part-sierrezuela-1
* grupo: 1
* Curso escolar: 2021/2022
* Asignatura: Evolución y Gestión de la Configuración.

## Miembros del grupo
| Miembros | Implicacion |
| ------------- | ------------- |
| [Danko, Siamion](https://github.com/siadan)  | 10 |
| [Figueroa Gómez, Servando](https://github.com/Servandofg12)  | 10  |
| [Ramos Arrondo, Javier](https://github.com/javramarr1)  | 10  |
| [Rodríguez Elena, Francisco Javier](https://github.com/FranciscoJRE14)  | 10  |

## Enlaces de interés:
* [Repositorio de código](https://github.com/egc-sierrezuela1/decide)
* [Despliegue Heroku](https://egc-sierrezuela.herokuapp.com/)

## Indicadores del proyecto
| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Incremento |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| [Danko, Siamion](https://github.com/siadan) | 30 | 10  | 400  | 13 | 5 | Implementación de validaciones simples para el formulario de sugerencia, test de carga con Locust para la creación de sugerencias e implementación del recuento D'Hondt y Sainte Lagüe. |
| [Figueroa Gómez, Servando](https://github.com/Servandofg12)  | 60  | 32  | 1920  | 11  | 14  | Desarrollo de login para cabina y formulario del modulo cabina, así como opacar que no pueda votar en los que no tiene permiso de censo. Implicación alta en la integración con los distintos tipos de recuento y votación. Despliegue con máquina virtual y Heroku con integración continua mediante GitHub Actions.  |
| [Ramos Arrondo, Javier](https://github.com/javramarr1) | 55  | 8  | 384  | 10  | 9 | Desarrollo del formulario del módulo cabina, recuento de votos de la propuesta a votar que se muestra en la misma, recuento Borda en postproc. Implicación alta en la integración con los distintos tipos de recuento.  |
| [Rodríguez Elena, Francisco Javier](https://github.com/FranciscoJRE14) | 60  | 19  | 584 | 6  | 15 | Desarrollo de login para cabina y formulario del modulo cabina, así como mejorar su interfaz gráfica y opacar que no pueda votar en los que no tiene permiso de censo. Implicación alta en la integración con los distintos tipos de recuento y votación.  Despliegue con máquina virtual y Heroku con integración continua mediante GitHub Actions. |

Cabe destacar, que el compañero [Luis Pardo López](https://github.com/luiparlop1) participó activamente como miembro de nuestro grupo hasta diciembre, cuando abandonó el proyecto por haber aprobado la asignatura.

## Integración con otros equipos
* [Decide-part-sierrezuela-3](https://github.com/egc-sierrezuela-3/decide): Como el módulo de Voting y de Postproc están estrechamente relacionados entre sí, nos hemos integrado con el equipo 3 para poder aplicar los distintos tipos de recuento sobre las nuevas votaciones que se crean.

## Resumen ejecutivo

Nuestro grupo ha desarrollado dentro del sistema Decide los módulos de Booth(Cabina) y PostProc. Se mantuvo, una vez se organizó el grupo part, una conversación en la que elegir qué grupo iba a hacer modificaciones sobre que módulo. Se entregó el acta fundacional, en la que se declaraban una serie de normas básicas para nuestro correcto funcionamiento como grupo. Posteriormente se dejó una semana de margen para pensar o investigar acerca de posibles incrementos. En una reunión se decidieron aplicar los incrementos funcionales que se detallarán posteriormente. Estos se comentaron con los otros grupos part para tener conciencia de cara a futuras integraciones comunes.

La primera tarea referente al proyecto ha sido la de redactar los documentos de [gestión de código fuente](https://github.com/egc-sierrezuela/decide/wiki/Gesti%C3%B3n-de-C%C3%B3digo-Fuente), [gestión de incidencias](https://github.com/egc-sierrezuela/decide/wiki/Gesti%C3%B3n-de-Incidencias) y [gestión de commits](https://github.com/egc-sierrezuela/decide/wiki/Gesti%C3%B3n-de-Commits), por lo que el trabajo ha seguido el mismo patrón desde el primer momento.

Como comentábamos anteriormente, se van a mencionar las funcionalidades implementadas como parte del proyecto, aunque más tarde se detallarán en la descripción del sistema. Comencemos con el módulo de cabina:
* Mejora de la interfaz de usuario: Creación de una pantalla por la que navegar para realizar votaciones, sustituyendo a la antigua cabina única.
* **Formulario de sugerencia para nuevos temas sobre los que votar:** Funcionalidad añadida a la cabina, no sólo se vota sino que ahora se pueden dar ideas sobre posibles encuestas futuras.
* **Recuento de votos sobre la propuesta a votar:** Rápido conteo que permite a los votantes saber cuántas personas han participado en la votación, sin desvelar los votos por opción 
* **Opacidad de la cabina:** Garantizar que la pantalla donde se muestra la votación sea segura y a ella no puedan acceder personas que no estén censadas ni tengan permisos para ello.

Por su parte, el módulo de postprocesado se también se debe integrar con el módulo de votaciones que ha mejorado el grupo [egc-sierrezuela-3](https://github.com/egc-sierrezuela-3/decide/wiki) y en el se han desarrollado numerosos tipos de recuento:
* **Ley de paridad:** Igualar el valor del voto de hombres y mujeres de manera proporcional.
* **Recuento Borda:** Asignar coeficientes en orden decreciente para votaciones que se realizan en orden de preferencia.
* **Ley d'Hont:** Asignar escaños de manera proporcional entre todos los votos encontrados en el censo.
* **Sainte-Laguë:** Similar a la ley d'Hont pero con penalizaciones mayores para un reparto más equitativo de escaños.

Además de la realización de test para todos los incrementos, se han agregado también test de navegación a la cabina con `selenium` y test de carga para ver la capacidad de soporte del formulario de sugerencia con `locust`.

Para el despliegue se han producido distintas condiciones. Nuestro repositorio, [egc-sierrezuela1](https://github.com/egc-sierrezuela1/decide) ha utilizado dos ramas: [deployDocker](https://github.com/egc-sierrezuela1/decide/tree/deployDocker) y [deployGitHubActions](https://github.com/egc-sierrezuela1/decide/tree/deployGitHubActions) que contienen los documentos de configuración necesarios para su despliegue en Docker y en Heroku combinado con la integración continua (gracias al archivo django.yml de la carpeta .github/Workflows), respectivamente. Por otro lado, el repositorio común ha optado por el uso de Vagrant en lugar de Docker (se encuentra en la rama [deployVagrant](https://github.com/egc-sierrezuela/decide/tree/deployVagrant)). El procedimiento para la integración continua y el despliegue en Heroku se ha vuelto a repetir, en la rama [deployGitHubActions](https://github.com/egc-sierrezuela/decide/tree/deployGitHubActions).


## Descripción del sistema
El sistema Decide es una plataforma de voto educativa que se utiliza en esta asignatura y se caracteriza por la cantidad de módulos que intervienen en su funcionamiento. Estos permiten que exista la posibilidad de que diferentes grupos de trabajo puedan compenetrarse y trabajar a la par en partes totalmente separadas para obtener un proyecto software que proporcione como resultado una aplicación funcional y con capacidad de navegación a través de ella para dar uso a esas funcionalidades.

### Resumen de Decide
Como acabamos de mencionar, decide cuenta con un alto número de módulos al estar desarrollada a partir del framework de Django que se complementan para que cada uno de ellos cumplan una única función en el sistema y sobre los que se pueda trabajar de manera independiente. Los distintos módulos que componen la **arquitectura** del sistema son los siguientes, más adelante explicaremos la relación que poseen entre ellos:
* El módulo **base** únicamente posee funcionalidades comunes sobre el sistema, que sirven de apoyo para el desarrollo en los distintos módulos.
* **Authentication**, como bien indica su nombre, sirve para la autenticación mediante usuario y contraseña de los votantes para poder acceder a la pantalla en la que se realiza la votación.
* En el módulo **census** se almacena la relación entre votaciones y votantes, es decir, se nos indica qué persona puede acceder a cada votación para emitir su voto. Si una persona intenta acceder a una votación pero no se encuentra registrada en el censo, la aplicación no permitirá que vote.
* El módulo **voting** es aquel en el que se almacenan las votaciones que se realizan. La votación la conforman una descripción, las fechas de inicio y de final, que se asignan automáticamente una vez se abre o se cierra la votación, el auth que consiste en la url de la página y que se toma como referencia para crear una clave pública, y las propias preguntas pertenecientes a la votación. Estas preguntas contienen a su vez las posibles opciones de respuesta junto a un número identificador. Cabe destacar que el módulo de la votación está preparado para que se puedan realizar numerosos incrementos a partir de él, ya que se pueden variar las votaciones en tipo (elección múltiple, varias preguntas), como en la ponderación para los resultados(recuento por peso, aplicación de distintas leyes de conteo).
* **Booth**, o cabina de votación, es la pantalla en la que entra el usuario para acceder a una votación en curso, y así poder proceder a votar.
* Esos votos emitidos se almacenan en el módulo **store**, que mediante un proceso de cifrado, los guarda a la espera que se finalice la votación y se pase a hacer un recuento.
* **Mixnet** se ocupa de generar la clave necesaria para descifrar los votos. En el proceso de recuento, el voto se vuelve anónimo, se separa el identificador del votante de la opción elegida que se traduce nuevamente a texto plano eliminando la codificación, y posteriormente se reorganizan los votos para así garantizar que no se filtra ningún votante.
* **Postproc** es el módulo que se encarga de adecuar el resultado de los votos al tipo de votación que se ha elegido. Es decir, dependiendo de la ley que se aplique el valor de los votos puede variar. Existen muchas posibilidades, entre ellas la ley de paridad, que permite igualar el valor de votos entre hombres y mujeres o la ley d'Hont, que es la que se utiliza en las elecciones políticas en España, donde se dividen de igual manera los resultados obtenidos entre el número de escaños totales.
* Por último, el módulo de **visualizer** consiste en un frontend donde se ven reflejados los resultados obtenidos de una forma gráfica, bien sea a través de tablas o diagramas, según se termine personalizando de una manera u otra.

Una vez conocemos todas y cada una de las partes de las que se compone el sistema, la relación entre los distintos módulos se puede obtener de una manera muy intuitiva. Todo gira alrededor de las votaciones, que son el eje fundamental de la aplicación, y el resto de módulos están referidos a ellas. Alguna de las relaciones más importantes son las siguientes:
* El módulo **authentication** relaciona **booth** con el **censo** de usuarios, para así comprobar que la persona que hace login y trata de acceder a la cabina de voto realmente lo puede hacer ya que se encuentre registrada en el censo.
* El resultado de la acción de votar que se produce en la **cabina** se almacena en el módulo **store**, que recibe ese voto cifrado que más tarde será descifrado a través del **mixnet**, del que anteriormente explicamos su funcionamiento.
* Ese descifrado de voto producido en **mixnet**, se traslada como ya hemos mencionado al módulo de **postproc** para aplicarle la fórmula correspondiente y que el resultado se muestre de manera correcta en las gráficas del **visualizer**.
* La pieza que completa el puzzle y le da sentido a Decide es el módulo de votación, que de una manera u otra está unida a todos los módulos que acabamos de exponer.

Como se puede observar, a pesar de que se trata de una aplicación muy modularizada y cada uno de ellos tiene una función característica que lo hace indispensable, existen múltiples conexiones entre ellos para desempeñar una funcionalidad común. Nuestro grupo part se ha centrado en realizar incrementos para los módulos de booth y postproc, y se detallarán a continuación.

***
### Descripción de Booth
***
El subsistema de Cabina se encarga de mostrar en una interfaz las votaciones que se encuentran en curso. Esta permite a los usuarios acceder al formulario de votación siempre y cuando esta se haya iniciado y el votante esté dentro del censo que le autoriza a votar. Antes de desarrollar los incrementos en este módulo, únicamente se podía acceder a una votación concreta a través de la url, con el identificador específico correspondiente. En cualquier otro caso, se lanzaba un error 404. La funcionalidad principal que se ha añadido ha sido la introducción de una interfaz intermedia que sirva como menú y a partir de ahí poder navegar por la cabina con mayor libertad.

En total  se han producido 4 incrementos en este módulo, con sus respectivas validaciones y pruebas, además de algunas correcciones sobre el sistema que se recibió. Aquí se muestra una lista con todos ellos, que más tarde se detallarán:
* Mejora de la interfaz de usuario.
* Implementación de un formulario de sugerencia para nuevos temas sobre los que votar.
* Implementación de un recuento de votos sobre la propuesta a votar.
* Garantizar la opacidad de la cabina de voto para los usuarios que no están censados en la votación a la que piensan acceder.

### Vista arquitectónica

El subsistema de booth muestra las votaciones abiertas en las que está censada la persona que le entrega el módulo de voting en forma de un JSON que contiene todos los datos pertenecientes a ella y almacena los resultados cifrados del voto del usuario en el módulo store.
Además se han hecho llamadas a los módulos de auth para el inicio y la persistencia de la sesión y census a través de una petición a la base de datos para comprobar aquellas votaciones en las que el usuario estaba censado.

### Vista funcional

A continuación se explican en detalle los incrementos funcionales que se han realizado sobre este módulo.

**Mejora de la interfaz de usuario**

Como se detalló al inicio de la descripción de cabina, era necesaria la implementación de una interfaz intermedia a la que el usuario pudiese acceder sin necesidad de ser redirigido directamente a una votación. Para ello, ahora a través de la url `/booth/` se pide un inicio de sesión, tras el cual se muestra una pantalla donde se puede elegir entre entrar a una votación en la que se esté censado o realizar un formulario de sugerencia.

```
{% block content %}
<div id="app-booth">
<nav class="navbar navbar-light bg-info">
    <a class="navbar-brand" href="#">
      <img src="../../static/booth/images/decideD.png" width="40" height="30" class="d-inline-block align-top" alt="">
      Decide
    </a>
    {% if usuario_valido == 1 %}
    <b-navbar-nav class="me-auto" v-if="!signup">
        <b-nav-item>
            <a href="{% url "logout" %}">Logout</a>
        </b-nav-item>
    </b-navbar-nav>
    {% endif %}
</nav>
<h1 class="display-2">Bienvenido, {{user}}</h1>
<br>
<br>
<table class="table">

    <thead>
        <tr>
          <th scope="col">#</th>
          <th scope="col">Formulario para sugerencias</th>
          <th scope="col">Puede votar en estas votaciones:</th>
        </tr>
    </thead>
    <tbody>
        <tr>
          <th scope="row"></th>
          <td><a id="id_sugerencias" href="sugerenciaformulario/">Formulario de sugerencia</a></td>
          <td>
            {% for s in sol %}
            <p>ID del voto: {{s}} <a href="{{s}}">Acceder a la cabina del voto</a></p>
            {% endfor %} 
        </td>
        </tr>
</table>

<div class="rounded mx-auto d-block" >
    <img src="../../static/booth/images/votaciones.png"
  </div>
{% endblock %}
```

Aquí se puede ver el bloque de contenido de la página de inicio creada, donde en primer lugar se comprueba que el usuario sea válido para permitirle el acceso. Una vez verificada la identidad se muestran el enlace a la página del formulario de sugerencia y aquellas votaciones abiertas en las que el votante está censado. Esa información se recibe del método `get_pagina_inicio(request)` del `views.py`, que es el siguiente.

```
@login_required(login_url="/booth/login")
def get_pagina_inicio(request):
    res = []
    sol = []
    template = 'booth/inicio.html'
    user_actual = request.user
    usuario_valido = User.objects.all().filter(id=user_actual.id).count()
    num_censos_votante_actual = Census.objects.all().filter(voter_id=user_actual.id).count()
    censos_votante_actual = Census.objects.all().filter(voter_id=user_actual.id)
    for censo in censos_votante_actual:
        voto_valido = Voting.objects.all().filter(id=censo.voting_id)
        if voto_valido[0].end_date != None:
            if voto_valido[0].end_date.strftime('%Y-%m-%d %H:%M') < datetime.today().strftime('%Y-%m-%d %H:%M'):
                res.append(True)
                sol.append(censo.voting_id)
        else:
            res.append(False)
            sol.append(censo.voting_id )
    x = list(zip(res,sol))
    u = []
    for t,y in x:
        if t == False:
            u.append(y)
    sol = u
    return render(request, template, {"censos": censos_votante_actual, "num_censos":num_censos_votante_actual,
            "user":user_actual, "usuario_valido": usuario_valido,"res":res,"sol":sol})
```

Como se puede observar, previamente al método se exige que se haya iniciado la sesión para que se muestre la vista.

**Implementación de un formulario de sugerencia para nuevos temas sobre los que votar**

Una vez se ha dedicado un incremento a la apariencia, se pasa a las funcionalidades que aportan una mayor variedad a la página. Decide, además de ser una plataforma de voto, ahora también será un altavoz para aquel que necesite lanzar una pregunta pero no goce de la capacidad y repercusión suficiente para ello. Se ha pensado por ejemplo en una comunidad de vecinos en la que le puedan llegar sugerencias al administrador para las formule en forma de preguntas a los propios vecinos.

En el formulario se exigen un título, la fecha en la que se pretenda hacer y un cuadro de texto para que la persona exponga los motivos que le llevan a sugerir esa votación.   

**Implementación de un recuento de votos sobre la propuesta a votar**

A aquellos usuarios que pertenecen al censo de una votación se les permite ahora ver el número total de personas que han participado en esa encuesta hasta el momento. Para ello, se hace una llamada en la vista de la cabina al módulo store para, mediante un filtro, extraer el número de votos que se han encontrado de una votación. El resultado se muestra en la misma interfaz debajo de la pregunta.

`context['votos'] = Vote.objects.all().filter(voting_id=voting_id).count()`

Se pasa por el context la petición de los votos pertenecientes a la votación a la que se ha accedido y se traslada el dato a la vista.

**Garantizar la opacidad de la cabina de voto para los usuarios que no están censados en la votación a la que piensan acceder**

Un incremento que surgió a raíz del desarrollo de los anteriores y sirve como mejora de la seguridad y la privacidad de los asuntos por los que se vota era intentar garantizar al usuario y a aquellos que lanzaban las encuestas que a las votaciones sólo podían acceder las personas que estuviesen registradas en los censos correspondientes. Anteriormente no existía problema para que cualquier usuario autenticado, independientemente de si estaba inscrito en el censo o no, accediese y viese la pregunta que se lanzaba aunque después no se le permitiese votar. Mediante esta funcionalidad hemos garantizado que no sólo desde la página de inicio no se muestren aquellas votaciones en las que no se está censado, si no que incluso el intento de acceso a través de la url se ha limitado.

```
        censos_votante_actual = Census.objects.all().filter(voter_id=voter_id)
        puede_votar = False
        for censo in censos_votante_actual:
            if not puede_votar:
                if voting_id == censo.voting_id:
                    puede_votar = True
        context["puede_votar"] = puede_votar#con esto nos lo llevamos a la vista
```

Con este bucle y estas condiciones dentro del método `def get_context_data(self, **kwargs)` de la clase de boothView se comprueba si la persona que intenta acceder a la votación está incluida en el censo

***
### Descripción de PostProc
***
El subsistema de PostProcesado está pensado para aplicar las leyes electorales sobre los resultados planos obtenidos descifrados en el módulo de mixnet. Este simplemente traduce los datos almacenados en store, para que luego postproc le aplique la fórmula conveniente. Se aplica una ponderación sobre los datos para recalcular el peso de cada voto según la ley que elija aplicar el creador de la votación. De los incrementos implementados, hasta un total de cinco, el más conocido probablemente sea el referido a la ley d'Hont, que corresponde a la ley electoral vigente en España y en otros muchos países.

Al igual que en el módulo de booth, todos los incrementos que se han realizado contienen su propio set de pruebas. Se detallan a continuación:
* Ley de paridad
* Recuento Borda
* Ley d'Hont
* Sainte-Laguë

El soporte para múltiples preguntas estaba pensado para su implementación, y de hecho se trabajó sobre él. Sin embargo, por pequeños problemas de coordinación, se han decidido eliminar finalmente los progresos sobre esa funcionalidad y dejarla como incremento futuro.

### Vista arquitectónica

Como se ha mencionado previamente, los votos pertenecientes a una votación se almacenan cifrados en el módulo store y se descifran en el subsistema de mixnet. A partir de ahí, el módulo de las votaciones envía un JSON a postproc en el que se indica el tipo de votación elegida junto a las opciones y el valor de los votos y los campos relevantes para procesar los resultados. Una vez se han aplicado las ponderaciones se envía otro JSON al módulo visualizer añadiéndole los valores obtenidos después del postprocesado para que se muestren por pantalla a través de tablas o gráficos. 

### Vista funcional

El JSON que llega al views.py incluye la pregunta con un tipo de procesado y las propias opciones que contiene, entre ellas el número de la opción en sí y los votos recibidos en total para cada una, junto con datos específicos del tipo de procesado. El método de post analiza y compara el type que recibe como parámetro para poder hacer la llamada al método oportuno para que realice el postprocesado.

```
def post(self, request):      

        out = []
        questions = request.data

        for q in questions:
            result = None
            t = q['type']
            opts = q['options']

            if t == 'IDENTITY':
                result = self.identity(opts)
            if t == 'BORDA':
                result = self.borda(opts)
            if t == 'EQUALITY':
                result = self.equality(opts)
            if t == 'SAINTE_LAGUE' or t == 'HONDT':
                result = self.proportional_representation(opts, t)
                
            out.append({'type': t, 'options': result})

        return Response(out)
```

Esta función que se muestra a continuación sirve para hacer un postprocesado básico, sin aplicar ningún valor proporcional a los votos, simplemente los traslada. Es la función creada por defecto, junto a la que se han añadido los nuevos métodos a partir de leyes diferentes.

```
    def identity(self, options):
        out = []

        for opt in options:
            out.append({
                **opt,
                'postproc': opt['votes'],
            })

        out.sort(key=lambda x: -x['postproc'])
        return out
```


Como se puede observar, la request posee un campo `type` que indica el tipo de recuento que se va a aplicar en ese postprocesado. Se llama a las funciones que se han implementado y se van a explicar a continuación, y son estas las que devuelven el resultado concreto.

**Ley de paridad**

La primera forma de recuento añadida ha sido la ley de paridad. Gracias a ella se permite que, dependiendo del número de hombres y mujeres que participan en la votación, los votos se ponderen para conseguir que los votos de ambos géneros tengan el mismo valor. Por ejemplo, supongamos que en una encuesta participan 5 hombres y 7 mujeres, pues la fórmula se encargará de regular los coeficientes para que el peso de los votos de los hombres se equiparen a los de las mujeres, en un modelo que busca la igualdad.

```
    def equality(self, options):
        out = []
        n_women = 0
        n_men = 0
        rel = 0.
        is_men_greater = False

        for opt in options:
            n_women += opt['votes_women']
            n_men += opt['votes_men']

        if n_women > n_men:
            rel = n_men/n_women
        else:
            rel = n_women/n_men
            is_men_greater = True

        for opt in options:
            votes = 0
            if is_men_greater:
                votes = opt['votes_women'] + opt['votes_men']*rel
            else:
                votes = opt['votes_men'] + opt['votes_women']*rel

            out.append({
                **opt,
                'postproc': round(votes),
            })

        out.sort(key=lambda x: -x['postproc'])
        return out
```

Para la aplicación de la ley de paridad, lo primero que se comprueba es el género predominante sobre el total de votantes para obtener la relación de proporcionalidad

**Recuento borda**

Algo diferente y más complejo al modelo de votación anterior es el recuento Borda. Se necesita para poder aplicar este tipo de postprocesado la posibilidad de votar según un orden de preferencia, y no elegir simplemente una opción. El votante ordena las opciones en función de sus gustos de mayor a menor y a partir de entonces se aplican las ponderaciones. El proceso de Borda es el siguiente. En primer lugar, se le asigna un coeficiente n menor o igual al número de opciones al valor preferido en la ordenación. Acto seguido se continúa con el siguente elemento de la lista, el que se multiplica por un coeficiente de n-1. Con los valores sucesivos en el orden de preferencia se aplica el mismo procedimiento hasta que el último elemento de la lista tenga un coeficiente multiplicador de 1.

```    
    def borda(self, options):
        out = []

        for opt in options:
            votos = 0
            preference = 0
            #Numero total de votos por questions para ordenar por preferencia
            n = len(opt['votes'])        
            while preference < n:
                #Preference es una variable que indica el orden de preferencia de las respuestas a las questions de las votaciones
                votos += (n-preference)* opt['votes'][preference]
                preference +=1
            out.append({
                    **opt,
                    'postproc': votos,
                })

        out.sort(key=lambda x: -x['postproc'])
        return out
```

Para el recuento a través de Borda se ha comprobado que todos los votantes ponen el mismo número de opciones a considerar. Aquellos que tengan una lista de un tamaño diferente se consideraran votos nulos. En las iteraciones se han declarado dos variables. La primera de ellas, `n`, indica el tamaño de la lista de votos para aplicarlo sobre el primer coeficiente. `Preference` indica el lugar en el orden en el que se encuentra el voto actual para extraerlo de la lista y aplicarle el descuento sobre el coeficiente.

**Representaciones proporcionales**

Los sistemas de representación proporcionales son aquellos sistemas electorales en los que el porcentaje de votos escrutados sobre cada opción determina de una manera proporcional el valor de los mismos en el resultado final. Este tipo de leyes pueden resultar muy beneficiosas porque el umbral de votos desperdiciados, o que poseen un valor bajo, es casi insignificante. Además es muy útil para que se disminuya la diferencia en peso entre zonas con censos muy extensos de aquellas con censos más reducidos, véase en el sistema electoral de nuestro país, siguiendo la ley d'Hont. Por contra, es mucho más difícil obtener sorpresas en votaciones en las que ya existen opciones asentadas.

La ley d'Hont se trata de un método de promedio mayor utilizado en numerosos países para el reparto de votos en escaños. El proceso aplicado es el siguiente: primero obtenemos la opción con mayor número de votos y le asignamos un escaño o punto. Seguidamente, dividimos los votos de esa opción entre el número de puntos que tiene actualmente más 1 y lo almacenamos. Este resultado es el que ahora se va a utilizar como número de votos de la opción que ha obtenido el punto en la comparativa con los demás resultados de la votación. Este procedimiento se repite hasta que se hayan asignado todos los puntos o escaños.

El sistema de Sainte-Lagüe se basa en el mismo principio de promedio mayor que la ley d’Hont. Sin embargo, este método penaliza con mayor severidad los partidos o opciones que ya hayan obtenido algún punto para que el reparto de escaños se haga de forma más equitativa. La penalización consiste en dividir el número de votos de la opción que ha conseguido un punto según la siguiente fórmula: n = nº de votos / (2*puntos obtenidos +1), donde el n obtenido es el nuevo número de votos que se va ha usar en la siguiente comparación.

```
    def proportional_representation(self, options, type): #EGC-GUADALENTIN
        out = []
        votes = []
        points_for_opt = []
        #Sainte Lague reparte los escaños de forma más equitativa, penalizando en mayor medida mientras más escaños tenga una opción
        multiplier = 2 if type == 'SAINTE_LAGUE' else 1
        points = options[0]['points']
        zero_votes = True

        for i in range(0, len(options)):
            votes.append(options[i]['votes'])
            points_for_opt.append(0)
            if zero_votes is True and options[i]['votes'] != 0:
                zero_votes = False

        if zero_votes is False:
            for i in range(0, points):
                max_index = votes.index(max(votes))
                points_for_opt[max_index] += 1
                votes[max_index] = options[max_index]['votes'] / (multiplier * points_for_opt[max_index] + 1)

        for i in range(0, len(options)):
            out.append({
                **options[i],
                'postproc': points_for_opt[i],
            })

        out.sort(key=lambda x: (-x['postproc'], -x['votes']))
        return out
```
Para ambas leyes se utiliza el mismo método, sin embargo existe un parámetro tipo que especifica de cual de las dos fórmulas se trata para que el multiplicador tenga un valor u otro. Ese coeficiente será de 2 en el caso de Sainte-Laguë, y 1 si se aplica la ley d'Hont.



## Visión global del proceso de desarrollo
Para afrontar el proceso de desarrollo para la implementación de nuestros incrementos, lo hemos dividido en diferentes etapas: _Creación de incidencias, Desarrollo, Revisión, Testeo e Integración_. Todas estas etapas, a excepción de la _Integración_, se realizan en el repositorio del subgrupo que se encarga de la implementación del correspondiente incremento. En el caso de la _Integración_, se realiza en el repositorio general del equipo.

### Creación de incidencias
Esta es la primera fase del proceso de desarrollo de un cambio o incremento. En esta etapa se deben crear las `Issues` de GitHub tal y como viene explicado en el documento de [Gestión de Incidencias](https://github.com/egc-sierrezuela/decide/wiki/Gesti%C3%B3n-de-Incidencias) de la wiki. Por lo general, las incidencias se crean por el Project Manager designado por cada grupo en la columna `Propuestas de cambio`, que más tarde se tendrán que aprobar por todo el grupo para pasarlas a `To Do`. Una vez realizado este procedimiento, se puede comenzar con la etapa de _Desarrollo_.

### Desarrollo
Esta etapa comienza cuando un desarrollador decide abordar una incidencia, moviéndola de la columna `To Do` a la de `In Progress`. Acto seguido, el desarrollador debe crear una nueva rama, tal y como viene descrito en el documento de [Gestión de Código Fuente](https://github.com/egc-sierrezuela/decide/wiki/Gesti%C3%B3n-de-C%C3%B3digo-Fuente) de la wiki, y comenzar el seguimiento del tiempo de desarrollo mediante la aplicación Clockify. Si la tarea a realizar es de documentación, no es necesario crear una rama nueva, simplemente se procede a editar el documento correspondiente de la wiki.

Para comenzar a trabajar en la incidencia, se debe tener el repositorio clonado en local. Si no se cumple con este requisito, se debe realizar un `git clone ‘url del repositorio correspondiente’`. Si ya tiene el repositorio en local, se debe actualizar los archivos con los cambios en remoto, si los hubiese, mediante el comando `git pull`. Finalmente se debe cambiar a la rama creada anteriormente para el desarrollo con el comando `git checkout ‘nombre de la rama’`. Una vez realizados estos pasos, da comienzo la implementación del código.

Si la tarea a realizar está asignada a varios desarrolladores debido a su complejidad, se aplicará la técnica de “Pair Programming” con la ayuda de un programa de comunicación como Discord.

Cuando se haya terminado con la implementación y probado que funciona en local, se debe realizar un `git commit` con los cambios utilizando la plantilla descrita en el documento [Gestión de Commits](https://github.com/egc-sierrezuela/decide/wiki/Gesti%C3%B3n-de-Commits) de la wiki. Una vez realizado este paso, se procede a la fase de _Testeo_.

### Testeo
Esta fase sólo tiene lugar si la tarea realizada es de código, debido a que la documentación, como es comprensible, no requiere de tests.

En esta etapa se deben crear los tests de la funcionalidad implementada durante el desarrollo. Para ello, el desarrollador debe crear una nueva rama test, tal y como viene descrito en el documento de [Gestión de Código Fuente](https://github.com/egc-sierrezuela/decide/wiki/Gesti%C3%B3n-de-C%C3%B3digo-Fuente) de la wiki, y comenzar el seguimiento del tiempo mediante la aplicación Clockify. Ahora se procede a realizar un procedimiento similar al descrito en la fase de desarrollo: se debe actualizar el repositorio local con el comando `git pull` y cambiar a la rama test creada con anterioridad mediante el uso del comando `git checkout ‘nombre de la rama’`. Una vez realizados estos pasos, se implementarán los tests de la funcionalidad, teniendo siempre en consideración los diferentes escenarios posibles que se pueden producir durante el uso cotidiano de la aplicación. Cuando se haya finalizado la implementación de todos los tests, se debe probar que se ejecutan satisfactoriamente en local.

En este momento, el desarrollador debe crear una `pull request` a la rama `develop` y la incidencia debe pasar a la columna `In Review`, dando paso a la siguiente etapa.

### Revisión
En esta fase un miembro del grupo que no haya trabajado en esa tarea debe revisar que la implementación del compañero sea correcta y no provoque errores. Una vez revisado, el revisor moverá la incidencia a la columna `Done`, cerrará la `Issue` y se dará por concluida la tarea. En caso de que la implementación sea deficiente, éste informará al miembro del grupo correspondiente a la tarea realizada y la moverá a `To do` para que se repita el proceso desde el principio.

En el caso de que se trate de una tarea de documentación, el revisor deberá ver que el documento en cuestión esté bien redactado y sin errores de ningún tipo. Una vez revisado, el revisor moverá la incidencia a la columna `Done`, cerrará la `Issue` y se dará por concluida la tarea. En caso de que la documentación sea deficiente, éste informará al miembro del grupo correspondiente a la tarea realizada y la moverá a `To do` para que se repita el proceso desde el principio.

### Integración
Para dar comienzo a esta fase del desarrollo, se debe crear en el repositorio general las tareas, tal y como viene detallado en el documento [Gestión de Incidencias](https://github.com/egc-sierrezuela/decide/wiki/Gesti%C3%B3n-de-Incidencias) de la wiki, correspondientes a la integración de los distintos módulos. Una vez creadas las tareas  y asignados los participantes de ambos grupos, estos deben hacer una reunión, que comenzará cuando la tarea se haya movido a la columna `In Progress`, en la que se llevará a cabo la integración de las funcionalidades implementadas por ambos grupos. Durante dicha reunión también se procede a arreglar los errores y conflictos que pueden surgir en la integración. Una vez terminada, la tarea se moverá a la columna `Done` y se dará por terminada.


## Entorno de desarrollo

Todos los miembros del equipo han optado por utilizar el sistema operativo de Linux instalado para el desarrollo del proyecto. Esto no fue así desde el primer instante, ya que existen varias alternativas que se fueron descartando o dejando de utilizar porque no cumplían todos los requisitos mínimos necesarios para el correcto funcionamiento de las herramientas, o su rendimiento estaba por debajo de las expectativas. Máquinas virtuales como VirtualBox ni se han llegado a plantear como una opción. Aunque todos los integrantes del grupo tienen como sistema principal Windows para el uso diario, la instalación de Ubuntu (de distintas maneras) ha resultado ser la opción correcta.

**WSL**, o Windows Subsystem for Linux, es un subsistema de Windows que aporta una interfaz que simula un Kernel de Linux, y permite correr aplicaciones propias de Ubuntu dentro del propio sistema Windows. Un miembro del equipo decidió utilizar esta vía hasta la aparición de la necesidad del uso de contenedores. Dado que no se trata de un kernel de Linux real, no se permiten realizar operaciones que involucren a su núcleo, como la construcción de controladores o cualquier otro movimiento que lo involucre y dependan de él, como es el caso de Docker.

### Ubuntu

Para instalar el sistema operativo, algunos han optado por hacer una partición del disco, mientras que otros se han decidido a conectar una memoria externa. En cualquier caso, es necesaria la descarga de la imagen de Linux en un USB preparado para el arranque con algún programa externo, como Rufus, para la instalación.

Se reinicia el ordenador y se accede a la BIOS para arrancar el sistema desde el USB. Al no tener todos los miembros el mismo terminal, las BIOS están organizadas de manera similar, pero diferentes. Pese a esto, todas deben tener un apartado de `boot` o arranque donde se puede elegir la opción deseada para iniciar el equipo. Elegimos la entrada del USB, y a partir de ahí se empieza a instalar el sistema operativo. Durante el proceso de configuración debemos elegir el lugar donde se va a almacenar y el tamaño del disco que se le debe asignar. Una vez tengamos se terminen de suceder las ventanas de configuración tendremos todo listo y ya podremos comenzar a navegar a través de un sistema Linux. Faltaría entonces instalar las herramientas de trabajo necesarias para comenzar con el proyecto.

### Herramientas para el desarrollo del proyecto

Como entorno de desarrollo IDE, todos los integrantes tienen instalado el **Visual Studio Code** como se recomendaba desde la asignatura, ya que otorga una mayor versatilidad y facilidad para instalar extensiones sobre los lenguajes de programación que otras como Eclipse. Al ser un proyecto a raíz del framework de Django (Django es un framework desarrollado desde una base de Python aunque las vistas de decide combinan otros como Vue y Javascript), se instalaron los plugin de Python y algunos snippets de otros lenguajes como JavaScript para eliminar errores que se muestran en las vistas, que no son tal, pero se suprimen las líneas que subrayan como error al código. El único indispensable es el de Python.

Una vez instalado el Visual Studio, el resto de herramientas se mencionan en las prácticas de la asignatura y se han seguido los procedimientos que se han explicado para su instalación y uso. A continuación se detallará un poco la forma de obtenerlas y cómo trabajar con ellas.

Para completar la instalación del sistema Decide, hay que seguir algún paso más. Teniendo instalado **Python** en el equipo, se debe crear un espacio o **entorno virtual** sobre el que se pueda ejecutar la aplicación durante el desarrollo. Se crea mediante el comando `python3 -m venv <nombre>`, y se activa a través de `source <nombre>/bin/activate`. Si es la primera vez que se trabaja sobre el proyecto, además deberá instalar los requisitos y ajustar la base de datos a su sistema mediante postgres. 

Además del conjunto de pruebas ya existente, se ha descargado la extensión webdriver de Chrome para la creación de test de navegación a través del framework de **Selenium**. Este permite simular los movimientos que ejecutaría un usuario real frente a nuestra aplicación.

Como herramientas de despliegue se han utilizado distintas fórmulas para el repositorio pequeño part, y para el repositorio general. Como egc-sierrezuela-1 se ha optado por el despliegue de la aplicación en un contenedor de **Docker**, mientras que el repositorio conjunto ha optado por el despliegue con una máquina virtual con **Vagrant**. Para realizarlo de forma correcta accedemos a la rama `deployVagrant` del repositorio, y dentro de la carpeta Vagrant se encuentran todas las configuraciones previas para la creación de la máquina virtual. Desde esa ubicación ejecutamos el comando vagrant up(habría que borrar máquinas virtuales previas en las que se hayan montado decide con vagrant destroy). Se lanza decide en la máquina virtual y se accede al puerto 8080. Para navegar por la aplicación con el superuser habrá que crearlo, para ello se utiliza vagrant ssh.

El despliegue en **Heroku** se aplica en la rama en la que también se hace la integración continua, `deployGitHubActions`. Para que todo esto se produzca se crea la carpeta oculta `.github/workflows`, que contiene dentro el fichero django.yml con las instrucciones de GitHub Actions para garantizar esa integración continua. El fichero tiene 3 jobs, dos de ellos de build que se ejecutan en paralelo y otro de deploy, con la información necesaria para lanzar la aplicación de Heroku.

```
deploy:
    needs: build
    runs-on: ubuntu-latest
    if: ${{github.ref == 'refs/heads/deployGitHubActions' }} 
    steps:
    - run: echo "🔎 The name of your branch is ${{ github.ref }}."
    - uses: actions/checkout@v1
    - uses: akhileshns/heroku-deploy@v3.12.12 # This is the action
      with:
          heroku_api_key: ${{secrets.HEROKU_API_KEY}}
          heroku_app_name: "egc-sierrezuela"
          heroku_email: "sierrezueladecide@gmail.com"
    - run: heroku run -a egc-sierrezuela sh -c "python decide/manage.py shell -c \"from django.contrib.auth.models import User; User.objects.filter(username='admin') or User.objects.create_superuser('admin', 'admin@example.com', 'admin')\""
```

Como se puede observar, utiliza la api key de Heroku y un comando para lanzar el despliegue

## Ejercicio de propuesta de cambio
Se propone como cambio en el proyecto realizar una pequeña modificación al recuento de votos según el método de representación proporcional, de forma que al emplear la ley D'Hondt, se aplique una penalización mayor a las opciones por punto conseguido. Para ello, se seguirán los pasos y reglas establecidos en los documentos [Gestión de Incidencias](https://github.com/egc-sierrezuela/decide/wiki/Gesti%C3%B3n-de-Incidencias), [Gestión de Código Fuente](https://github.com/egc-sierrezuela/decide/wiki/Gesti%C3%B3n-de-C%C3%B3digo-Fuente) y [Gestión de Commits](https://github.com/egc-sierrezuela/decide/wiki/Gesti%C3%B3n-de-Commits). 

### Creación de Incidencia
En primer lugar, se debe crear la incidencia en el tablero de Kanban de GitHub. Para ello, accederemos al [repositorio de nuestro grupo](https://github.com/egc-sierrezuela1/decide), entraremos en Projects y en postproc, puesto que se trata de un cambio en este módulo. Como esta incidencia ha surgido fuera de una reunión, se creará por el desarrollador en la columna `Propuestas de cambio` y se notificará al equipo, para que este le de el visto bueno y lo mueva a la columna `To Do`.
El Project Manager se encargará de crear la `Issue`, con un título como: "Modificación Ley D'Hondt" y  una descripción como, por ejemplo: "Se modificará el algoritmo de recuento de representación proporcional para que la ley D'Hondt tenga mayor penalización por punto obtenido". Acto seguido se añadirán las etiquetas `functionality`, `location: backend`, `priority: low` y `type: internal`, debido a que se trata de la implementación de una funcionalidad del backend de prioridad baja y que solo se refiere a nuestro subgrupo. Al crear la `Issue`, GitHub generará un ID automáticamente. Para este ejemplo, supongamos que es #20.

### Creación de rama
En este paso, lo primero será clonar el repositorio, si es que no lo tenemos ya en local, mediante el comando:
`git clone https://github.com/egc-sierrezuela1/decide.git`

Acto seguido, entraremos en la carpeta donde hemos clonado el proyecto y cambiaremos a la rama develop con el comando:
`git checkout develop`

Ahora procederemos a la creación de la rama en la que vamos a trabajar, siguiendo las reglas especificadas en el documento de [Gestión de Código Fuente](https://github.com/egc-sierrezuela/decide/wiki/Gesti%C3%B3n-de-C%C3%B3digo-Fuente). Como se trata de una feature de postproc con ID 20, la rama recibirá el nombre de "feature/postroc-20". Usamos el siguiente comando:
`git branch feature/postproc-20`

Por último, cambiaremos a la nueva rama mediante el comando:
`git checkout feature/postproc-20`

### Implementación
Antes de empezar a modificar el código, deberemos iniciar sesión en Clockify, comenzar a cronometrar el tiempo y mover nuestra `Issue` a `In Progress`.
Para implementar este cambio, deberemos acceder al módulo postproc en nuestro proyecto decide y abrir el archivo `views.py`. Aquí buscaremos la función "proportional_representation", que será que debamos modificar. La penalización por punto adquirido se hace mediante un multiplicador definido por la variable multiplier. En el caso actual de D'Hondt es igual a 1. Nosotros lo modificaremos para que sea 3 y por lo tanto el código quedaría así:

```
def proportional_representation(self, options, type):
        out = []
        votes = []
        points_for_opt = []
        #Sainte Lague reparte los escaños de forma más equitativa, penalizando en mayor medida mientras más escaños tenga una opción
        multiplier = 2 if type == 'SAINTE_LAGUE' else 3
        points = options[0]['points']
        zero_votes = True

        for i in range(0, len(options)):
            votes.append(options[i]['votes'])
            points_for_opt.append(0)
            if zero_votes is True and options[i]['votes'] != 0:
                zero_votes = False

        if zero_votes is False:
            for i in range(0, points):
                max_index = votes.index(max(votes))
                points_for_opt[max_index] += 1
                votes[max_index] = options[max_index]['votes'] / (multiplier * points_for_opt[max_index] + 1)

        for i in range(0, len(options)):
            out.append({
                **options[i],
                'postproc': points_for_opt[i],
            })

        out.sort(key=lambda x: (-x['postproc'], -x['votes']))
        return out
```

### Despliegue en local
Ahora tendremos que comprobar que el cambio funciona, desplengando el proyecto en local. Primero tendremos que activar nuestro entorno virtual con:
`source "nombre_del_entorno"/bin/activate`

Acto seguido, entraremos en la carpeta de decide y lo iniciaremos con el comando:
`python manage.py runserver`

Finalmente, podemos crear una votación, votar, hacer el recuento y comprobar que el resultado obtenido coincide con el esperado. Hecho esto debemos parar nuestro cronómetro de Clockify y proceder con los siguientes pasos.

### Commit y push del cambio
Lo primero será añadir el archivo modificado al staging con el comando:
`git add .`

Ahora realizaremos el commit siguiendo el módelo de mensaje especificado en el documento de [Gestión de Commits](https://github.com/egc-sierrezuela/decide/wiki/Gesti%C3%B3n-de-Commits):
```
git commit -m "Titulo: Modificación Ley D'Hondt

Mensaje: Se ha modificado el método de representación proporcional para que D'Hondt tenga un multiplicador de 3 para la penalización por puntos

Que queda por hacer: Nada

ID: XX-01"
```
El XX del ID son las iniciales del nombre y el primer apellido del desarrollador que ha realizado el cambio, si ha sido, por ejemplo, Siamion Danko, deberá poner SD-01.

### Pull request y revisión
Lo siguiente será realizar la pull request a develop para subir los cambios realizados. Para ello, entraremos en GitHub y solicitaremos una pull request que vaya de nuestra rama a la de develop. Llegados a este punto, moveremos la `Issue` a la columna `In Review` y avisaremos a nuestros compañeros de grupo para que revisen el código implementado.

Ahora uno de los compañeros deberá asignarse como revisor de la pull request, comprobar el código y ejecutarlo en local para ver que funciona. Hecho esto, si todo está correcto, aceptará la pull request, moverá la `Issue` a la columna `Done` y la cerrará.

### Integración en master
El último paso, será implementar el cambio en la rama máster, para ello se realizará una reunión con todos los miembros del grupo y se realizará una pull request de develop a master. Durante esta reunión, se corregirán entre todos los asistentes los diversos conflictos que puedan surgir.

Una vez terminada la reunión, se dará por finalizado el proceso de implementación del cambio.

## Conclusiones y trabajo futuro

El trabajo desarrollado en este proyecto por nosotros, el grupo egc-sierrezuela-1, ha pasado por distintas fases a lo largo del proceso, algunas más exitosas y otras en las que no se ha producido la coordinación perfecta para el correcto avance. Sin embargo, gracias a la documentación desarrollada al inicio del proyecto en la que se aclaraban las pautas a seguir en todos los momentos del proceso, se han podido enderezar y reconducir las situaciones de conflicto. En ese aspecto, como grupo part estamos muy satisfechos del camino seguido. Los documentos de gestión se generaron al inicio, por lo que se han consultado desde un primer momento, y se han mantenido un número de reuniones óptima para mantener un seguimiento constante de los progresos individuales de los miembros, por lo que ninguno se retrasado en exceso en tus tareas.

Han surgido varios problemas, en especial en la integración, por que se han tomado decisiones que no han sido las más acertadas y deberían cambiar para futuros proyectos. En primer lugar, la idea de hacer un fork de un repositorio para cada grupo part quizás no haya sido la más brillante, ya que se ocultan más los procesos que va siguiendo cada grupo. Por otro lado, aunque la comunicación ha sido constante a través de servicios de mensajería directa, se han echado en falta más reuniones formales para el seguimiento conjunto como grupo. Y como error más importante, el dejar la integración total con los otros grupos como última tarea ha provocado que se hayan tenido que hacer muchas correcciones, cuando se supone que como mucho habría que hacer algún fix sencillo para terminar de encajar los módulos. Errores a corregir para los próximos proyectos software.

Quedan pendientes como futuras implementaciones una serie de ideas que por diversos motivos se ha decidido no incluir en el proyecto por el momento.
* Sería interesante añadir finalmente el soporte para múltiples preguntas, que a pesar de que se hicieron issues y se trabajó al respecto, se entendió mal el concepto y se decidió no incluir en la versión final para así evitar errores.
* Se podría llegar al siguiente nivel en cuanto al formulario de sugerencias. En lugar de simplemente exponer lo que se quiere encuestar, permitir que el usuario cree una votación y sea el administrador quien decida si la lanza. Eso ahorraría trabajo a la persona a cargo de la administración y el usuario estaría seguro que se ha entendido bien lo que solicita.
* Independientemente de que se implemente la función anterior, podría existir una pantalla en la que el administrador vea muestreadas todas las sugerencias que le han llegado, evitando así que tenga que entrar a la página de `/admin` a consultarlas.
* Fuera de los módulos asignados a nuestro equipo de trabajo, sería útil hacer 'listas' de censos, es decir, para conjuntos de personas acostumbradas a participar en las mismas votaciones hacer que al crear una votación dirigida a ellos, se pueda seleccionar esa lista y automáticamente aparezcan en el censo todas esas personas.
* Como un incremento mayor y mucho más costoso, se podría adaptar el código para entregarlo como aplicación móvil, algo mucho más al alcance de todos.

Además de todos estos posibles incrementos, también sería bueno para el funcionamiento de la aplicación comprobar el código ya redactado en busca de posibles mejoras en rendimiento y refactorizaciones. Por último, como se ve en todas las páginas web, el estilo y diseño de la página se están constantemente actualizando, por lo que mejoras en el css deberían siempre estar incluidas como incremento.