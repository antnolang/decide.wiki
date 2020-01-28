Esta documentación es una evolución de la [documentación del proyecto del M3](https://github.com/decide-dialga/decide/wiki/%5Bvoting%5D-Documento-del-Proyecto). Por lo tanto, gran parte de la información permanecerá intacta o con pequeñas modificaciones.

| Índice |
|-------|
|[1. Resumen ejecutivo](#1-resumen-ejecutivo)|
|[2. Descripción del sistema](#2-descripción-del-sistema)|
|[3. Visión global del proceso de desarrollo](#3-visión-global-del-proceso-de-desarrollo)|
|[4. Entorno de desarrollo](#4-entorno-de-desarrollo)|
|[5. Gestión de incidencias](#5-gestión-de-incidencias)|
|[6. Gestión del código fuente](#6-gestión-del-código-fuente)|
|[7. Gestión de la construcción e integración continua](#7-gestión-de-la-construcción-e-integración-continua)|
|[8. Gestión de liberaciones, despliegue y entregas](#8-gestión-de-liberaciones,-despliegue-y-entregas)|
|[9. Ejercicio de propuesta de cambio](#9-ejercicio-de-propuesta-de-cambio)|
|[10. Conclusiones y trabajo futuro](#10-conclusiones-y-trabajo-futuro)|

# 1. Resumen ejecutivo
Los cambios del proyecto se han centrado en especializar el sistema para llevar a cabo las votaciones para el Senado. Empezamos el proyecto con un sistema muy genérico para hacer votaciones de diversos tipos. Sin embargo, esta generalidad hacía que hubiera casos de uso que fueran más trabajosos de lo que podrían ser o que existieran modelos de datos que permitían estados que no eran consistentes para el caso concreto de votaciones para el Senado.

Para este proyecto se presupone que se recibirá un listado con todos los candidatos de todos los partidos políticos para cada una de las provincias. Estos candidatos son los elegidos en base a unas elecciones primarias en cada uno de los partidos políticos. La principal funcionalidad implementada gira en torno a esto: crear las votaciones de forma automática a partir de un fichero de candidatos para el Senado.

Todos estos cambios se han llevado a cabo en consonancia con otros tres equipos en los que cada uno se ha centrado en un módulo concreto del sistema Decide. En nuestro caso, nos hemos centrado en el módulo de Voting.

Por otro lado, se han seguido una pautas comunes entre todos los equipos en cuanto a la [gestión de incidencias](#5-gestión-de-incidencias), [gestión del código](#6-Gestión-del-código-fuente), y [gestión de integración](#7-gestión-de-la-construcción-e-integración-continua) y [despliegue continuo](#8-gestión-de-liberaciones,-despliegue-y-entregas).

Para el M4, se han implementado mejoras en el ciclo de integración continua y se ha desarrollado una nueva funcionalidad en el módulo de voting para permitir la exportación de votaciones del sistema, junto con sus respectivos tests. Estas mejoras han sido realizadas de manera individual sin la integración con ningún otro equipo ni con ningún otro miembro de Decide-Dialga-Votación.

## Indicadores del proyecto (M4)
| Miembro del equipo                                    | Horas | Commits | LoC | Test | Issues | Incrementos |
|-------------------------------------------------------|-------|---------|-----|------|--------|-------------|
| [Nolé Anguita, Antonio](https://github.com/antnolang) |  32   | [8](https://github.com/antnolang/decide/commits?author=antnolang) | 367 |  1   | [3](https://github.com/antnolang/decide/issues?q=is%3Aissue+author%3Aantnolang+is%3Aclosed) | Exportar votaciones |

## Integración con otros equipos
Durante el **M3**, se ha realizado una integración completa con todos los subsistemas que conforman el equipo Decide-Dialga. Estos subsistemas son: 

* [Auth](https://github.com/decide-dialga/decide) 
* [Visualización](https://github.com/decide-dialga/decide)

Esta integración conforma desde la compartición del repositorio de código así como de Documentos comúnes y guías que han servido como pasos para realizar el proceso de manera conjunta y similar, siguiendo por parte de todos una misma línea.

A continuación, se referencia a la Documentación común de todos los equipos las cuales se han seguido durante todo el proceso: [Documentación común Decide-Dialga](https://github.com/decide-dialga/decide/wiki/%5BDialga%5D-Diario-de-trabajo-com%C3%BAn)

Durante el **M4**, tal y como se indica en la sección anterior, no ha habido ningún tipo de integración con ningún otro equipo ni con ningún otro miembro de Decide-Dialga-Votación.

# 2. Descripción del sistema
El subsistema Voting se encarga de la administración de los votos, preguntas y respuestas.

Cabe destacar que Voting está relacionado con prácticamente todas los demás subsistemas de Decide, ya que al testear Voting se realiza prácticamente todo el proceso de la aplicación. Empezando por la creación de la propia votación hasta el recuento de los votos almacenados(posprocesado). 

Los cambios realizados durante el **M3** son los siguientes:

1. Introducir las votaciones del senado mediante un fichero creado previamente, el cual es procesado y como resultado crea las votaciones necesarias. 
2. Método auxiliar para comprobar que efectivamente el fichero cumple con los requisitos comprendidos en el pliego de condiciones mencionado en el siguiente apartado de este documento.
3. Eliminación de votos asociados a una votación eliminada previamente.
4. Denegar la opción de poder crear un censo cuyo atributo voting_id no exista.
5. Corregir un bug que al asignarles el mismo id a dos questionoption, en cabina se comportaba de manera inusual sin saber que questionoption debe seleccionar.
6. Arreglar métricas de Codacy.
7. Al crear una votación te redirije a un formulario para introducir el fichero excel creado previamente.

Los cambios realizados durante el **M4** son los siguientes:
1. El ciclo de integración continua se ha migrado de forma que trabaje de manera aislada al ciclo de integración continua del proyecto del M3. De esta forma se tiene total libertad para modificar cualquier parte del ciclo de integración continua sin tener que solicitar credenciales ni permisos a otros miembros de otros equipo de Decide-Dialga.
2. El fichero `.travis.yml` ha sido simplificado para simplificar el propio ciclo de integración continua:
    * Se han eliminado varias líneas y variables de entorno que no estaban siendo usadas o que no aportaban ninguna utilidad.
    * Se ha eliminado el procedimiento para mover a una rama `production` el código en producción. Se entiende que ya existe la rama `master` para dicho objetivo.
    * Se ha eliminado código duplicado como por ejemplo la creación de la base de datos.
    * Se ha eliminado la estructura de stages del ciclo de integración. Interesa que sea todo secuencial, de forma que si los tests fallan no se haga ningún tipo de despliegue.
    * Ahora heroku se integra correctamente dentro del ciclo de integración continua y se ejecutan despliegues automáticos cuando se producen cambios en la rama master que pasan todos los tests.
3. Se han realizado modificaciones en el procedimiento de importación de candidatos para facilitar el parseado de los datos durante la exportación de los mismos:
    * Los nombres de los candidatos ahora son almacenados escribiendo primero los apellidos y después el nombre, separado por comas.
    * Ahora se almacena el género de cada uno de los candidatos como un atributo más.
    * El formato del fichero excel de importación ha cambiado ligeramente. Las columnas "Primer Apellido" y "Segundo Apellido" se han unido en una sola columna "Apellidos". Asímismo, los valores de la columna "Sexo" pasan de ser "Hombre"/"Mujer" a ser "H"/"M".
4. Se ha añadido un botón "Export candidates file" junto a "Add voting" en el listado de votaciones. Este nuevo botón ejecuta un proceso para exportar todos los candidatos de las votaciones existentes en el sistema y crear un fichero excel con el mismo formato que los ficheros excel usados para importar votaciones.

# 3. Visión global del proceso de desarrollo
Para la recopilacion de requisitos hemos acudido a la wiki de la asignatura, de manera mas concretatamente en el pliego de condiciones del proyecto. Éste pliego se puede encontrar en el siguiente [link](https://1984.lsi.us.es/wiki-egc/index.php/Pliego_de_condiciones_del_proyecto_19-20).

Para la parte de implementación el entorno de desarrollo usado se explica en la siguiente sección de este documento. Pero siendo más concisos el framework utilizado ha sido Django para realizar la implementación y las pruebas. En el caso de las pruebas se ha acompañado de las herramientas travis y codacy vistas en esta asignatura.

Para la documentación, se ha hecho uso de la wiki del repositorio del código.

Para el despliegue y el mantenimiento se ha hecho uso del software Heroku visto también en la asignatura y explicado con mayor certeza más abajo en este mismo documento.

## Ejemplo de cambio en el sistema
Para este ejemplo se seguirá el procedimiento llevado a cabo durante el M4, el cuál difiere un poco respecto al procedimiento llevado a cabo durante el M3:

1. Alguien crea una incidencia de acuerdo al [procedimiento definido en la gestión de incidencias](https://github.com/decide-dialga/decide/wiki/Gestión-de-incidencias#1-una-persona-desea-reportar-una-incidencia)
2. Un desarrollador se asigna la tarea de acuerdo a [lo establecido en la gestión de incidencias](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-de-incidencias#2-un-desarrollador-desea-asignarse-una-nueva-tarea).
3. En caso de ser aceptada la incidencia, el desarrollador abre una terminal en su repositorio local de decide-dialga y se va a la rama de su subsistema: en caso de ser voting `git checkout voting`.
4. Crea una rama para trabajar sobre la incidencia. Suponiendo que es una incidencia en la que se solicita una nueva funcionalidad, ejecuta el siguiente comando `git checkout -b voting-feature/description_feature`.
5. El desarrollador realiza los cambios oportunos y realiza los commits siguiendo [lo establecido en la gestión del código](https://github.com/decide-dialga/decide/wiki/Gestión-del-código).
6. Una vez finalizado con todos los commits, pushea la rama creada junto con todos los commits a Github usando el siguiente comando `git push --set-upstream origin voting-feature/description_feature`.
7. Ir al repositorio de Github en el navegador y crear el pull-request de la rama `voting-feature/description_feature` a `voting`. El desarrollador se autoasigna el pull-request, le añade la etiqueta `voting`, añade el pull-request al proyecto `Issues management` y finalmente indica que pertenece al milestone 4. En cuanto al título y descripción, se debe seguir el procedimiento tal y como se detalla en la [gestión del código fuente](https://github.com/decide-dialga/decide/wiki/Gestión-del-código)
8. Una vez que el pull-request ha pasado correctamente los builds y los checks de codacy, debe procederse al mergeo.
9. Una vez mergeado en `voting`, eliminar la rama `voting-feature/description_feature`.
10. El desarrollador debe ir a su terminal, cambiar a la rama voting `git checkout voting`, traerse los cambios añadidos `git pull` y comprobar localmente que todo sigue funcionando como debe.
11. Este mismo procedimiento debe repetirse para el pull-request de `voting` a `develop` y de `develop` a `master`

Para ilustrar este procedimiento se presenta un ejemplo de issue y sus correspondientes commits y pull-requests realizados en el proyecto:
- [Issue](https://github.com/antnolang/decide/issues/1)
- [Commit](https://github.com/antnolang/decide/commit/21ca3d820d5d1df968c910897b30d61d022a4e89)
- [Pull-request](https://github.com/antnolang/decide/pull/4)

# 4. Entorno de desarrollo
Los miembros del equipo han optado por usar sistemas operativos basados en GNU/Linux. La mayoría de los miembros han usado _Oracle Virtual Box 5.2.28_ donde se han instalado
_Ubuntu Server 18.04 LTS_ , uno de los integrantes al usar de manera local una distribución de Linux llamada _Manjaro 18.1.4_ ha optado por realizar los desarrollos en dicho sistema.

En todos estos sistemas operativos se han instalado las siguientes herramientas:

* Python 3

`sudo apt install python3`

* [Visual Studio Code IDE](https://code.visualstudio.com/)
* [Pycharm 2019.2](https://www.jetbrains.com/pycharm/download/#section=linux) y [Pycharm 2019.3.1](https://www.jetbrains.com/pycharm/download/#section=linux)
* [PostgreSQL](https://www.postgresql.org/)

Pasos para su instalación:
1. `sudo apt update`
2. `sudo apt install postgresql postgresql-contrib`

* [Git](https://git-scm.com/download/linux)

Pasos para su instalación:

1. `apt-get install git`

Configuramos nuestra cuenta:

1. `git config --global user.name "user_name"`
2. `git config --global user.email email@domain.com`
 
Tras instalar todas las anteriores herramientas, es momento para traernos el repositorio de código donde se almacena el proyecto a nuestra máquina de desarrollo. Para este caso, vamos
a hacer un `clone` del repositorio actual usando el comando:

`git clone https://github.com/decide-dialga/decide.git`

Una vez obtenidos todos los archivos del proyecto, pasamos a ejecutar nuestro proyecto, para esto,
podemos usar dos herramientas: [Docker](https://www.docker.com/) o [Entornos Virtuales](http://docs.python.org.ar/tutorial/3/venv.html).

### Docker
Si nos decantamos por usar Docker, debemos de seguir esta [guía](https://www.digitalocean.com/community/tutorials/como-instalar-y-usar-docker-en-ubuntu-16-04-es) 
donde nos explica como instalarlo. Una vez instalado, realizamos las siguientes acciones:

1. Nos movemos al directorio `docker` usando:
`cd docker' 
2. Levantamos el contenedor docker usando:
`docker-compose up -d`
3. Tras esto, podemos acceder al proyecto poniendo la url
`http://10.5.0.1:8000/admin`

### Entornos Virtuales
Para desplegar Decide en el entorno virtual lo primero que debemos hacer es:

1. Crear un espacio virtual

 `python3 -m venv <myenvname>`

2. Cambiar a un espacio virtual

`source bin/activate`

3. Creamos en el directorio decide/decide un archivo local_settings.py con estructura similar a esta:

![image](https://user-images.githubusercontent.com/36482719/72225284-f4aa2280-3583-11ea-9c77-b9fbcef4447f.png)

4. Tras esto, debemos de instalar las dependencias que están el fichero _requirements.txt_ existente en el directorio raíz del proyecto:

`pip install -r requirements.txt`

5. A continuación debemos crear la base de datos con postgres:

`sudo su - postgres`

`psql -c "create user decide with password 'decide'"

`psql -c "create database decide owner decide"

6. Tras esto realizaremos las migraciones:

`python ./manage.py makemigrations`

`python ./manage.py migrate`

7. Para terminar, creamos un super-usuario y ejecutamos el servidor:

`python ./manage.py createsuperuser`

`python ./manage.py runserver`

# 5. Gestión de incidencias
En el [siguiente enlace](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-de-incidencias), aparece toda la información acerca de esta sección.

# 6. Gestión del código fuente
En todo proyecto de desarrollo informático existen diversas técnicas de gestión del código fuente que nos permite realizar un control y gestión de las distintas versiones que han tenido los ficheros existentes.

La gestión del código fuente es igual para todos los subsistemas que componen el proyecto Decide-Dialga ya que es un apartado que ha sido coordinado y que se le ha puesto especial enfasis para su correcto desarrollo por su nivel de importancia.

A continuación se va a realizar una explicación de cómo se ha llevado a cabo este apartado dentro del subsistema votación:

Para este proceso, se ha seguido con el habitual flujo de trabajo de Git. Dicho flujo establece que debe haber dos ramas principales: `master `y `develop`.

* Master: Contiene una versión estable del proyecto preparado para su puesta en producción. Nadie puede realizar ningún commit hacia dicha rama, sólo se podrá crear Pull Requests para su posterior revisión.
* Develop: Contiene una versión del código que debe ser comprobada antes de su puesta en producción. Al igual que ocurre con la rama master, ningún miembro del equipo podrá realizar un commit, sólo Pull Requests. 

Una vez tenemos estas dos ramas principales del proyecto, se crea un rama por cada subsistema del proyecto, en nuestro caso hemos creado un rama llamada `voting`que contendrá una versión estable de cada una de las nuevas funcionalidades o mejoras desarrolladas. A su vez por cada nueva funcionalidad o mejora que se quiera realizar sobre el código existente, se va a crear una rama que debe seguir el siguiente patrón: 

> [subsistema]-feature/[nombre de la funcionalidad/mejora]

Un ejemplo de rama de mejora para el subsistema voting sería:

> voting-feature/senate_candidates_input

Los desarrolladores realizarán un commit a su rama `feature` una vez por semana mínimo desde que empiezan a desarrollar dicha funcionalidad. Los commits deben seguir el siguiente patrón (ejemplo para nuestro subsistema):

```
[<tipo>](voting) <Titulo>
# Línea en blanco
<Descripción>
# Línea en blanco
<Pie>
```
Un ejemplo real siguiendo la plantilla de commits sería el siguiente [38a95c9](https://github.com/decide-dialga/decide/commit/38a95c9e7e925e7c26b39e2e98c988cbebb35984):
![image](https://user-images.githubusercontent.com/36482719/72211404-11365400-34cb-11ea-9421-a5d0650b68ac.png)

Una vez desarrollada la nueva funcionalidad o mejora por parte del desarrollador, debe realizar un Pull Request a la rama del subsistema del que forma parte, dichos Pull Request deben seguir la misma plantilla que para los commits. Tras crearlo, los miembros del equipo encargados de la revisión comprobarán que cumplen con los estándares previstos y que pasen las comprobaciones de integración contínua y de calidad del código. Por último y tras aceptar los cambios, el coordinador del subsitema realizará el merge de la rama `feature `a la rama `voting`. 

Ejemplo de [pull request](https://github.com/decide-dialga/decide/pull/125) creado desde la rama voting:

![image](https://user-images.githubusercontent.com/36482719/72211530-3c21a780-34cd-11ea-818e-9bfc13e20f18.png)

El coordinador de la rama `voting `será el encargado de crear los _Pull Requests_ de dicha rama a `develop`, los revisores de estos se irán rotando entre los encargados de las revisiones de los _Pull Requests_ de los subsistemas. Tras el visto bueno, se volverá a crear un último _Pull Requests_ de `develop`a `master` siguiendo la misma línea de revisiones que en `develop`, este último paso se dará tras revisar por parte de los subsistemas el correcto funcionamiento de sus mejoras en la rama `develop`.

Para terminar, tras llevar los cambios a `master`, se eliminarán las ramas `features `para evitar que se almacenen ramas "muertas" en el repositorio.

Se deja una referencia a la gestión del código común a todos los subsistemas que componen el proyecto Decide-Dialga donde podrá encontrar el proceso detallado de las pautas que se deben adoptar para llevar unas buenas prácticas.

[Gestión del código del proyecto Decide-Dialga](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-del-c%C3%B3digo)

# 7. Gestión de la construcción e integración continua

## Gestión de dependencias
La **gestión de las dependencias** y sus **versiones** es una de las problemáticas de la entrega del código fuente. 

Por este motivo, se hace necesario recoger las pautas a seguir para obtener y mantener los entregables de código fuente de las diferentes iteraciones funcionales que se van a realizar a lo largo de este proyecto. 

Se identifican dos tipos de dependencias, las propias del proyecto y las externas por uso de librerías externas.

#### **requirements.txt**

Como medida principal, las dependencias del proyecto se describirán en el fichero `requirements.txt`. 

#### **librerías externas**

Para hacer uso de librerías externas de `CSS` o `JS`, éstas se incluirán dentro de las carpetas '/decide/static/css' y '/decide/static/js', respectivamente.

Tanto para agregar recursos al archivo `requirements.txt` como para incluir librerías a las carpetas `css` y `js`, se procederá acorde a lo descrito en la [gestión de incidencias](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-de-incidencias), solicitándose la mejora correspondiente al [**coordinador de su módulo**](https://github.com/decide-dialga/decide/wiki) y éste al gestor de la rama `master`.

## Empaquetado

El empaquetado del código fuente se automatizará con Travis y se configurarán las variables de entorno en la propia aplicación, mientras que las instrucciones de la automatización estarán en el fichero `travis.yml`, de uso común, permitiendo realizar **releases** a los coordinadores en la rama `master`.

De esta manera, un miembro de [decide-dialga](https://github.com/decide-dialga) se encargará de configurar Travis, que en cada push ejecutará el archivo `travis.yml` y servirá para evaluar los pull-requests, previos al merge de ramas.

## Versionado

Para el versionado se va seguir la siguiente nomenclatura:

`MX-build.Z-YYYY` _Ej. M2-build.84-2019_

- X : El número del milestone.
- Z : El número del build en Travis.
- YYYY : Denota el año cuando se realiza la build.

De esta manera, se consigue una denominación sucesiva y que evidencia el número de contribuciones al proyecto.

## Proceso de integración utilizado durante el M3

### Uso de ramas

La descripción de las ramas del sistema se detalla [aquí](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-del-c%C3%B3digo). 

### Merge de ramas

Se desarrollarán **features** y se harán *pull-requests* sobre cada rama principal del submódulo. 

Ejemplo: 

- vis-feature/darkMode: es una feature del módulo visualizer

    Esta rama solicitará mediante *pull-request* su integración hacia la rama principal de su módulo, `vis`, correspondiente al módulo de visualización.

### Travis

Con la configuración descrita en el apartado anterior, en cada *push* se hará un *build* y se ejecutarán los tests, facilitando el análisis y el mantenimiento de los estándares de calidad de código fijados.

### Feat y Fix

Durante la semana, se permitirá desarrollo de nuevas funcionalidades (*feat*) y arreglo de errores (*fix*) de las ramas de los submódulos. Éstas se harán según lo descrito en la [Gestión del Código](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-del-c%C3%B3digo), creando nuevas ramas a partir de la principal del submódulo y generando los correspondientes *pull-requests* de cada rama.

### Ramas master y develop

Los viernes, se realizarán merge de cada feature y fix de los submódulos, a la rama principal del submódulo, dando por concluido el periodo de desarrollo de la iteración.

Posteriormente, se verificará el correcto funcionamiento de cada módulo previo al merge hacia `develop`.

Una vez juntado todo en `develop`, se verificará el correcto funcionamiento de la aplicación completa. Hay dos opciones:
 - si todo funciona correctamente, se procederá a realizar merge a `master`.
 - si se detectan fallos, se abrirán peticiones de cambio y arreglos.

#### **Pull-request de subsistema a develop**

Los coordinadores crearán los pull-request a develop y asignarán la revisión de éstos dos miembros del equipo del subsistema en cuestión.

En el pull-request del subsistema a `develop` se debe indicar de manera escueta, los pasos para probar la funcionalidad implementada.

El viernes, cada subsistema debe tener el pull-request de su rama principal a `develop`. Ese mismo día, los revisores #1 y #2 deben publicar (si ocurriese el caso) las issues correspondientes antes de las 00:00. En caso de que hubiese issues, el subsistema afectado debe solventarlas antes del sábado a las 00:00.

Si el domingo existiensen nuevas issues se comunicarían con alta prioridad al susbistema para arreglarlas antes de las 16:00. (Si hubiese algún tipo de problema no contemplado aquí, se prodecería a gestionar el problema de manera manual).

#### **Pull-request de develop a master**

El pull-request será creado por uno de los coordinadores y tendrá como revisor a otro de los coordinadores de los 
distintos subsistemas. El domingo por la tarde, se procederá a hacer el merge de la rama `develop` a `master` mediante un 
*pull-request* de uno de los coordinadores y deberá ser aceptado por otro coordinador.

#### **Borrar ramas**

Las ramas se eliminarán semanalmente cuando se haga el merge hacia develop (los encargados de eliminarlas serán los coordinadores) cuando todo esté integrado y funcionando. 
Si fuera necesario realizar arreglos sobre una *feature*, se creará una issue asociada y una rama nombrada como *fix*, con el nombre de la feature que arregla.
Ejemplo:
 - **feat**: vis-feature/darkMode
 - **fix**: vis-feature/fixDarkMode

#### **Actualizar ramas de los subistemas**

Una vez que se integra todo en `develop` y se solucionan los conflictos, se hace un merge a `master`. 

Posteriormente, se actualizarán las ramas principales de los módulos con la versión última de `develop`.

El merge de la rama `develop` hacia la rama de cada subsistema se hace el domingo entre las 21:00 y las 00:00, los encargados son los [**coordinadores**](https://github.com/decide-dialga/decide/wiki) de cada subsistema.

## Proceso de integración utilizado durante el M4

Durante este milestone, se ha seguido de la forma más fiel posible el proceso de integración del M3. Se ha trabajado sobre ramas hijas de `voting` que posteriormente han sido mergeadas en la propia rama voting mediante pull-requests. Este mismo procedimiento se ha seguido para el pull-request de `voting` a `develop` y de `develop` a `master`. En todos y cada uno de los pull-requests se han ejecutado los tests de travis y las comprobaciones de codacy. Sin embargo, ha habido una serie de pautas descritas en el proceso de integración utilizado durante el M3 que no se han seguido:
- Se han ignorado las fechas y horas establecidas para realizar, revisar y mergear los pull-requests. Esto se debe principalmente a que durante el milestone 4 no existe ningún tipo de integración con otras personas y por limitaciones de tiempo.
- No existen revisores en ninguno de los pull-requests ya que no se ha realizado ningún tipo de integración con otras personas en este milestone.

## Herramientas utilizadas

A continuación, se describen las herramientas utilizadas para la gestión de la integración.

### Travis 

Es una herramienta para controlar el servidor de integración continua, mediante el cual se verifica la correcta integración del código generado por los miembros de cada subsistema.

Esta herramienta se configura simultáneamente en los ficheros del proyecto y en la propia web.

La configuración del archivo `travis.yml` permite orquestar la instalación del entorno para ejecutar el software en desarrollo y verificar mediante tests funcionales y unitarios, la correcta ejecución de la aplicación. Al mismo tiempo, permite verificar si el nuevo código es integrable con el existente, en base a los parámetros de configuración de la calidad del código.

En el caso de [decide-dialga](https://github.com/decide-dialga/decide) se ha realizado una configuración de travis para que realice un *build* cada vez que se realice un *push* al repositorio de github.

![Configuración de los builds al realizar push](https://github.com/decide-dialga/decide/blob/master/resources/travis-push-and-branch-config.JPG)

En el caso de que el push sea sobre la rama `master`, se generará una release con un `tag` (según se ha indicado en la sección del versionado) y se creará un `.zip` con el código fuente de la release (según se ha indicado en la sección empaquetado).

Además, en el fichero `travis.yml` se configura un despliegue en heroku de la release generada.

Además, para travis se han configurado una serie de variables de entorno necesarias para el correcto funcionammiento del build:
* CODACY_PROJECT_TOKEN: token de codacy para su correcta integración con travis
* EMAIL_TRAVIS: email de github
* USER_TRAVIS: usuario de github
* MILESTONE_TRAVIS: número de milestone
* NOMBRE_ZIP: decide-dialga

Dentro del fichero `travis.yml` también se configura la ejecución de tests de calidad del código. Para lo cual hemos usado codacy y flake8, seleccionando en cada plataforma, los indicadores de calidad que nos comprometimos a corregir.

### Codacy

Con codacy, el grupo se asegurará de que la calidad del código de cada _push_ se encuentre dentro del marco de aceptación que ha decidido y especificado en este documento.

Aquí se muestra la configuración de los indicadores de código:

![Pylint](https://github.com/antnolang/decide/blob/master/resources/codacy-pylint-pattern-list.JPG)
![bandit](https://github.com/antnolang/decide/blob/master/resources/codacy-bandit-pattern-list.JPG)

En el README.md se han actualizado los badges que provee codacy para reflejar correctamente el nivel de calidad del código generado.

![badges](https://github.com/antnolang/decide/blob/master/resources/badges-decide-dialga.JPG)

### Flake8

Con flake8, el grupo se asegurará de que la calidad del código de cada push se encuentre dentro del marco de aceptación que ha decidido y especificado en este documento.

Esta es la configuración de flake8 en el fichero travis.yml

* `flake8 --select E501,E265,E225 . --exclude __pycache__,./*/migrations/,./decide/`

Flake8 comprueba tres métricas de calidad que tienen que ver con códigos de estilos relacionados con espacios en blanco mal colocados o que faltan. Además se excluyen una serie de ficheros que no nos interesa controlar su calidad (`--exclude`).

### Heroku

Es una plataforma para el despliegue de proyectos.

El milestone 4 del proyecto decide del subgrupo decide-dialga, está desplegado [aquí](https://decide-dialga-votacion-m4.herokuapp.com/).

Se ha optado por una configuración de despliegue en Heroku desde travis, aprovechando la posibilidad de configurar en travis.yml su despliegue. Para ello, cuando se actualice la rama master, se ejecutará un build de travis que ejecutará los tests. Si el sistema pasa los tests correctamente, comenzará su despligue de forma automática en heroku (al mismo tiempo que se realiza una _release_ en el repositorio de github)

## Indicadores de calidad de los builds que ha utilizado para guiar su proceso

* Variables no utilizadas:
Las variables no utilizadas deben ser eliminadas del código fuente.
* Imports no utilizadas:
Las importaciones no utilizadas deben ser eliminadas del código fuente.
* Métodos no utilizados:
Los métodos no utilizados deben ser eliminados del código fuente.
* Líneas demasiado largas (<80):
Las líneas con una longitud mayor a 79 caracteres deben ser acortadas para estar dentro de este intervalo.
* hardcoded-default password:
Las contraseñas por defecto escritas en el código fuente deben ser eliminadas.
* Añadir espacio al block-comment (#_):
Añadir un espacio en blanco entre la almohadilla # y la primera letra del comentario.
* Hacer pruebas de nuevas funcionalidades:
Los nuevos incrementos funcionales deben tener al menos una prueba creada para obtener una buena cobertura de tests.

# 8. Gestión de liberaciones, despliegue y entregas
Para el despliegue de nuestro proyecto se usará la herramienta Heroku, la cual es una empresa que ofrece "Plataformas como servicios" y nos permite despreocuparnos de tareas de mantenimiento de infraestructura (por ejemplo de aprovisionamiento y administración de servidores) de las soluciones que ofrecen "Infraestructura como Servicio" (Amazon EC2).

## Licencias de Software
Heroku tiene como base de su sistema operativo Debian o, en la nueva plataforma, el sistema basado en Debian Ubuntu. Es capaz de soportar diversos lenguajes de programación como PHP, Java, Python,etc. Para desplegar nuestro proyecto funcionando correctamente, esta herramienta nos proporciona "piezas fundamentales" para el modelo de arquitectura llamadas Dynos los cuales están basados en contenedores Linux. Cada dyno se aisla del resto por lo que los comandos que se ejecutan no afectan a otros. Todo esto se almacena en un archivo denominado _Procfile_ que veremos más adelante.

Por último, Heroku nos proporciona de manera gratuita una serie de productos que son de gran ayuda para el despligue, el que usamos para nuestro proyecto se denomina Heroku Postgres necesario para nuestra base de datos.

## Proceso definido de despliegue
El proyecto esta configurado para integrar el despliegue continuo en travis, de forma que por cada build que pase los tests en la rama master, se despliega una nueva versión en heroku.

Para configurar este despliegue continuo, se ha seguido los pasos indicados en la práctica [Gestión de incidencias y integración continua completa](https://1984.lsi.us.es/wiki-egc/index.php/Gesti%C3%B3n_de_incidencias_y_integraci%C3%B3n_continua_completa) en la wiki de la asignatura.

Se han seguido literalmente todos los pasos de la wiki salvo algunos detalles: 
* Se ha modificado el fichero `settings.py` tal y como se indica en la wiki, pero previamente se ha hecho una copia de dicho fichero llamado `travis_settings.py`. De esta forma heroku utiliza por defecto el fichero `settings.py`, mientras que travis utiliza `travis_settings.py`. Esto se ha realizado de esta forma ya que las modificaciones necesarias para desplegar el proyecto en heroku producían algunos errores durante la ejecución de los tests en travis.
* Una vez creado por primera vez la app de heroku, ha sido necesario ejecutar los comandos que aparecen a continuación. El primer comando vincula el repositorio de git con heroku. El segundo dehabilita una característica no usada de django, de forma que se evita un error de despliegue: 
```
heroku git:remote -a "app name"
heroku config:set DISABLE_COLLECTSTATIC=1
```
* Una vez realizado el primer despliegue con éxito, es necesario ejecutar los comandos que aparecen a continuación: El primero permite abrir una consola para ejecutar comandos dentro de la instancia desplegada de heroku. El segundo crea un superusuario para django. Una vez que son ejecutados, ya no es necesario ninguna intervención manual durante el resto de despliegues lanzados por travis:
```
heroku run /bin/bash
python decide/manage.py createsuperuser
```

## Proceso definido de entregas e identificación de las mismas
Cada una de las entregas se corresponde con una versión estable del proyecto, como se ha comentado en el apartado **Gestión del código fuente** estas versiones estables se almacenarán en la rama `master`. Una vez se haya conseguido estabilizar, se realizará un empaquetado atomatizado del código utilizando la herramienta Travis y se configurarán las variables de entorno previamente en la propia aplicación, mientras que las instrucciones de la automatización estarán en el fichero `travis.yml` situado en el directorio raíz del proyecto, permitiendo realizar releases a los coordinadores en la rama `master`.

Con respecto al versionado, otro elemento común a todos los equipos que conforman Decide-Dialga, se realizará siguiendo la nomenclatura:

`MX-build.Z-YYYY` _Ej. M2-build.84-2019_
* X: Número del milestone.
* Z: El número del build en Travis
* YYYY: Año en el que se realiza el build.

# 9. Ejercicio de propuesta de cambio
En este apartado se presenta un ejercicio como propuesta concreta de cambio en la que a partir de un cambio que se requiera, se explica paso por paso lo que hay que realizar para llevar a cabo dicho cambio. Se seguirán los procedimientos definidos para el milestone 3.

Dicho esto, una propuesta de cambio suponiendo que el mismo usuario la va a realizar seguirá el siguiente proceso:

1. Un usuario realiza una issue especificando el cambio y una breve descripción del mismo. Se la autoasigna a él mismo, indica mediante las labels al subsistema que pertenece, la prioridad y el estado de ésta. Señalando también al proyecto y milestone que pertenece.

2. Una vez realizados los cambios, pushea los cambios a su rama en la que está trabajando para solventar esa issue. 

3. Realiza una pull-request de su rama donde está trabajando esta funcionalidad a la del subsistema para el que se está realizando este cambio.

4. Asigna como revisores a los consensuados por el equipo(en nuestro caso @ferruipli y @cramersito).

5. Estos comprueban que todo esté correcto. En caso afirmativo se realiza el mergeo a la rama del subsistema(voting), en otro caso, uno de los revisores creará una issue para resolver el problema del pull-request, asignando al usuario como responsable.

6. Repetir hasta que se pueda mergear.

# 10. Conclusiones y trabajo futuro
Durante la realización de las mejoras correspondientes en el proyecto Decide durante el curso 2019-2020 se han desarrollado diversos retos a la hora de abordar la coordinación entre todos los subsistemas existentes en Decide-Dialga. Estos retos han servido como aprendizaje para futuros proyectos ya que se ha tenido que estar en constante comunicación con numerosos coordinadores que, a su vez, han tenido que trasladarles a sus equipos la información oportuna. 

Otro de los puntos de aprendizaje ha sido la visión global que se obtiene a la hora de realizar una modificación en el proyecto, teniendo que realizar todo el proceso desde la apertura de la incidencia en GitHub hasta su puesta en producción, así como todo lo relativo a gestión del código, esta última como punto importante al haber tanto subsistemas involucrados en el proyecto.

Para terminar, se detallan una serie de mejoras para trabajos futuros en el subsistema Votación.
1. Personalización de las URLs. El administrador podrá editar la URL de las votaciones que cree. Un ejemplo de esta mejora sería cambiar la url de votación existente (http://10.5.0.1:8000/booth/<id_votacion>/) por otra más intuitiva (http://10.5.0.1:8000/booth/VotaciónTest/)
2. Cambiar la vista de administración de votaciones para que sea más amigable.
3. Restringir en el modelo que sólo pueda haber una pregunta por votación. Esto tiene que ver con la robustez del sistema.