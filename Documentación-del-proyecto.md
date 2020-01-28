Esta documentación es una evolución de la [documentación del proyecto del M3](https://github.com/decide-dialga/decide/wiki/%5Bvoting%5D-Documento-del-Proyecto). Por lo tanto, gran parte de la información permanecerá intacta o con pequeñas modificaciones.

# 1. Resumen ejecutivo
Los cambios del proyecto se han centrado en especializar el sistema para llevar a cabo las votaciones para el Senado. Empezamos el proyecto con un sistema muy genérico para hacer votaciones de diversos tipos. Sin embargo, esta generalidad hacía que hubiera casos de uso que fueran más trabajosos de lo que podrían ser o que existieran modelos de datos que permitían estados que no eran consistentes para el caso concreto de votaciones para el Senado.

Para este proyecto se presupone que se recibirá un listado con todos los candidatos de todos los partidos políticos para cada una de las provincias. Estos candidatos son los elegidos en base a unas elecciones primarias en cada uno de los partidos políticos. La principal funcionalidad implementada gira en torno a esto: crear las votaciones de forma automática a partir de un fichero de candidatos para el Senado.

Todos estos cambios se han llevado a cabo en consonancia con otros tres equipos en los que cada uno se ha centrado en un módulo concreto del sistema Decide. En nuestro caso, nos hemos centrado en el módulo de Voting.

Por otro lado, se han seguido una pautas comunes entre todos los equipos en cuanto a la [gestión de incidencias](#5.-gestión-de-incidencias), de gestión del código (sección 4), y gestión de integración (sección 5) y despliegue continuo (sección 6).

Se han implementado mejoras en el ciclo de integración continua y se ha desarrollado una nueva funcionalidad en el módulo de voting, junto con sus respectivos tests. Estas mejoras han sido realizadas de manera individual sin la integración con ningún otro equipo ni con ningún otro miembro de Decide-Dialga-Votación.

## Indicadores del proyecto (TODO)
| Miembro del equipo                                    | Horas | Commits | LoC | Test | Issues | Incrementos |
|-------------------------------------------------------|-------|---------|-----|------|--------|-------------|
| [Nolé Anguita, Antonio](https://github.com/antnolang) |       |         |     |      |        |             |

# 2. Descripción del sistema
Los cambios realizados para el M4 son los siguientes:
* TODO

# 3. Visión global del proceso de desarrollo
Sin cambios para este milestone.

# 4. Entorno de desarrollo
Sin cambios para este milestone.

# 5. Gestión de incidencias
[Documento de gestión de incidencias](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-de-incidencias)

# 6. Gestión del código fuente
Sin cambios para este milestone.

# 7. Gestión de la construcción e integración continua
Existen algunas modificaciones en este apartado para adaptarlo al contexto del M4 y también debido a algunas mejoras en el ciclo de integración continua, como por ejemplo la eliminación de la rama _production_, ya que no aportaba nada extra que no aportara ya la rama _master_. 

A continuación se describe de forma unificada toda la gestión de la construcción e integración continua para facilitar la comprensión de este apartado.

***

### Gestión de dependencias
La **gestión de las dependencias** y sus **versiones** es una de las problemáticas de la entrega del código fuente.

Por este motivo, se hace necesario recoger las pautas a seguir para obtener y mantener los entregables de código fuente de las diferentes iteraciones funcionales que se van a realizar a lo largo de este proyecto.

Se identifican dos tipos de dependencias, las propias del proyecto y las externas por uso de librerías externas.

**requirements.txt**

Como medida principal, las dependencias del proyecto se describirán en el fichero `requirements.txt`.

**librerías externas**

Para hacer uso de librerías externas de `CSS` o `JS`, éstas se incluirán dentro de las carpetas '/decide/static/css' y '/decide/static/js', respectivamente.

Tanto para agregar recursos al archivo `requirements.txt` como para incluir librerías a las carpetas `css` y `js`, se procederá acorde a lo descrito en la [gestión de incidencias](https://github.com/decide-dialga/decide/wiki/Gesti%C3%B3n-de-incidencias), solicitándose la mejora correspondiente al **[coordinador de su módulo](https://github.com/decide-dialga/decide/wiki)** y éste al gestor de la rama `master`.

***

### Empaquetado
El empaquetado del código fuente se automatizará con Travis y se configurarán las variables de entorno en la propia aplicación, mientras que las instrucciones de la automatización estarán en el fichero `travis.yml`, de uso común, permitiendo realizar **releases** a los coordinadores en la rama `master`.

De esta manera, un miembro de [decide-dialga](https://github.com/decide-dialga) se encargará de configurar Travis, que en cada push ejecutará el archivo `travis.yml` y servirá para evaluar los pull-requests, previos al merge de ramas.

***

### Versionado
Para el versionado se va seguir la siguiente nomenclatura:

`MX-build.Z-YYYY` _Ej. M2-build.84-2019_

* X : El número del milestone.
* Z : El número del build en Travis.
* YYYY : Denota el año cuando se realiza la build.

De esta manera, se consigue una denominación sucesiva y que evidencia el número de contribuciones al proyecto.

***

### Proceso de integración utilizado

TODO --> esto que hago tio?

***

### Herramientas utilizadas
A continuación, se describen las herramientas utilizadas para la gestión de la integración.

**Travis**

Es una herramienta para controlar el servidor de integración continua, mediante el cual se verifica la correcta integración del código generado por los miembros de cada subsistema.

Esta herramienta se configura simultáneamente en los ficheros del proyecto y en la propia web.

La configuración del archivo `travis.yml` permite orquestar la instalación del entorno para ejecutar el software en desarrollo y verificar mediante tests funcionales y unitarios, la correcta ejecución de la aplicación. Al mismo tiempo, permite verificar si el nuevo código es integrable con el existente, en base a los parámetros de configuración de la calidad del código.

En el caso de decide-dialga se ha realizado una configuración de travis para que realice un _build_ cada vez que se realice un _push_ al repositorio de github.

En el caso de que el push sea sobre la rama `master`, se generará una release con un `tag` (según se ha indicado en la sección del versionado) y se creará un `.zip` con el código fuente de la release (según se ha indicado en la sección empaquetado).

Además, en el fichero `travis.yml` se configura un despliegue en heroku de la release generada.

Además, para travis se han configurado una serie de variables de entorno necesarias para el correcto funcionammiento del build:
* CODACY_PROJECT_TOKEN: token de codacy para su correcta integración con travis
* EMAIL_TRAVIS: email de github
* USER_TRAVIS: usuario de github
* MILESTONE_TRAVIS: número de milestone
* NOMBRE_ZIP: decide-dialga

Dentro del fichero `travis.yml` también se configura la ejecución de tests de calidad del código. Para lo cual hemos usado codacy y flake8, seleccionando en cada plataforma, los indicadores de calidad que nos comprometimos a corregir.

**Codacy**

Con codacy, el grupo se asegurará de que la calidad del código de cada _push_ se encuentre dentro del marco de aceptación que ha decidido y especificado en este documento.

Aquí se muestra la configuración de los indicadores de código:

![Pylint](https://github.com/antnolang/decide/blob/master/resources/codacy-pylint-pattern-list.JPG)
![bandit](https://github.com/antnolang/decide/blob/master/resources/codacy-bandit-pattern-list.JPG)

En el README.md se han actualizado los badges que provee codacy para reflejar correctamente el nivel de calidad del código generado.

![badges](https://github.com/antnolang/decide/blob/master/resources/badges-decide-dialga.JPG)

**Flake8**

Con flake8, el grupo se asegurará de que la calidad del código de cada push se encuentre dentro del marco de aceptación que ha decidido y especificado en este documento.

Esta es la configuración de flake8 en el fichero travis.yml

* `flake8 --select E501,E265,E225 . --exclude __pycache__,./*/migrations/,./decide/`

Flake8 comprueba tres métricas de calidad que tienen que ver con códigos de estilos relacionados con espacios en blanco mal colocados o que faltan. Además se excluyen una serie de ficheros que no nos interesa controlar su calidad (`--exclude`).

**Heroku**

Es una plataforma para el despliegue de proyectos.

El milestone 4 del proyecto decide del subgrupo decide-dialga, está desplegado aquí (TODO).

Se ha optado por una configuración de despliegue en Heroku desde travis, aprovechando la posibilidad de configurar en travis.yml su despliegue. Para ello, cuando se actualice la rama master, se ejecutará un build de travis que ejecutará los tests. Si el sistema pasa los tests correctamente, comenzará su despligue de forma automática en heroku (al mismo tiempo que se realiza una _release_ en el repositorio de github)

***

### Indicadores de calidad de los builds que ha utilizado para guiar su proceso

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
En esta sección se ha modificado el apartado _Proceso definido de despliegue_. Sin embargo, al igual que en la sección 7, se describe de forma unificada todos los apartados para facilitar su comprensión.

Para el despliegue de nuestro proyecto se usará la herramienta Heroku, la cual es una empresa que ofrece "Plataformas como servicios" y nos permite despreocuparnos de tareas de mantenimiento de infraestructura (por ejemplo de aprovisionamiento y administración de servidores) de las soluciones que ofrecen "Infraestructura como Servicio" (Amazon EC2).

### Licencias de Software
Heroku tiene como base de su sistema operativo Debian o, en la nueva plataforma, el sistema basado en Debian Ubuntu. Es capaz de soportar diversos lenguajes de programación como PHP, Java, Python,etc. Para desplegar nuestro proyecto funcionando correctamente, esta herramienta nos proporciona "piezas fundamentales" para el modelo de arquitectura llamadas Dynos los cuales están basados en contenedores Linux. Cada dyno se aisla del resto por lo que los comandos que se ejecutan no afectan a otros. Todo esto se almacena en un archivo denominado _Procfile_ que veremos más adelante.

Por último, Heroku nos proporciona de manera gratuita una serie de productos que son de gran ayuda para el despligue, el que usamos para nuestro proyecto se denomina Heroku Postgres necesario para nuestra base de datos.

### Proceso definido de despliegue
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

### Proceso definido de entregas e identificación de las mismas
Cada una de las entregas se corresponde con una versión estable del proyecto, como se ha comentado en el apartado **Gestión del código fuente** estas versiones estables se almacenarán en la rama `master`. Una vez se haya conseguido estabilizar, se realizará un empaquetado atomatizado del código utilizando la herramienta Travis y se configurarán las variables de entorno previamente en la propia aplicación, mientras que las instrucciones de la automatización estarán en el fichero `travis.yml` situado en el directorio raíz del proyecto, permitiendo realizar releases a los coordinadores en la rama `master`.

Con respecto al versionado, otro elemento común a todos los equipos que conforman Decide-Dialga, se realizará siguiendo la nomenclatura:

`MX-build.Z-YYYY` _Ej. M2-build.84-2019_
* X: Número del milestone.
* Z: El número del build en Travis
* YYYY: Año en el que se realiza el build.

# 9. Ejercicio de propuesta de cambio
Sin cambios para este milestone.

# 10. Conclusiones y trabajo futuro
Sin cambios para este milestone.