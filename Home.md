# Decide-Io-Cabina
## Grupo 2
## ID de opera: 106
## Miembros del grupo:
* Arenas Arenas, Antonio: 4
* Bandrés Catalina, Guillermo: 5
* Molina Domínguez, Jorge Manuel: 4
* Núñez Arenas, Agustín: 5
* Ríos Zea, Alberto: 4
## Enlaces de interés:
* Repositorio de código: https://github.com/DecideIO-Cabina/decide-io-telegram
* Repositorio Integrado: https://github.com/DecideIO-Cabina/decide-io
* Portal de Opera: http://opera.eii.us.es/egc/public/trabajo/ver/id/106

## Resumen:
El trabajo que hemos desarrollado es un bot de Telegram que se comunica con la aplicación de Decide. Dada la popularidad de los chats, hemos pensado que sería una buena idea y haría mucho más útil Decide si llevamos las votaciones de esta a la mensajería instantánea. Por eso, nuestra solución pasa por Telegram, una plataforma ampliamente conocida que integra muchas soluciones para bots. Hemos hecho uso del lenguaje Java (Spring) para hacer un middleware entre Decide y el bot. Como conclusión podemos decir que ha sido un proyecto motivador donde hemos aprendido muchas cosas.

## Introducción y contexto:
Nuestro grupo en esta asignatura se encarga del subsistema de cabina de votación, es por ello que la idea de votar desde el móvil es muy interesante. Un bot de Telegram permite eso y más, gracias a que Decide implementa una arquitectura REST, hemos podido integrar el bot usando llamadas a la API para ejecutar acciones propias de Decide mientras al mismo tiempo nos integramos con el resto de modulos del mismo Decide.
Con este Bot un usuario registrado en Decide, podrá loguearse con su cuenta desde la aplicación de ordenado o móvil de Telegram y con ella podrá ver que votaciones es candidato, votar en ellas, buscar votación específicas, etc..

## Descripción del sistema:

El sistema ha sido implementado bajo el lenguaje Java debido al mayor conocimiento de este por parte de los miembros del grupo. El sistema trabaja en una arquitectura cliente-servidor en el que Decide actúa como servidor, el bot de Telegram como cliente y el sistema es un middleware entre ambos que coordina todos los comandos.

En cuanto a la funcionalidad, el sistema permite introducir las credenciales y, para cada usuario, ver las votaciones que por censo pertenecen al usuario, participar en una de ellas después de conocer su id por la opción anterior y ver todas las votaciones públicas.

### Cambios desarrollados para el proyecto
En cuanto a cambios desarrollados para el proyecto no se han implementado cambios ya que el sistema trabaja con Decide pero no lo modifica.


## Planificación del proyecto:

## Planificación del proyecto:
### Milestone 1:Sistema Funcionando con incremento
Finalización Dia 27 de Noviembre de 2018.

**Reunion 10 de Octubre de 2018**

Orden del día:
1º Conocer a todos los miembros del futuro grupo de la asignatura
2º Llevar a cabo la conformación definitiva del equipo de trabajo.
3º Intercambiar impresiones respecto a los horarios de asistencia a las sesiones de prácticas.
4º Acordar un horario de asistencia a las sesiones de prácticas.
5º Acordar próximo encuentro del grupo.
Acuerdos: 
1º Se llevan a cabo las presentaciones de todos los miembros. 
2º Se pone de manifiesto la conformidad de todos los miembros para formalizar el equipo de manera definitiva con los presentes.
3º Se dan a conocer las distintas limitaciones de horarios de los miembros a la hora de asistir a las sesiones prácticas, para poder alcanzar un consenso y elegir una franja horaria que satisfaga a todos los integrantes.
4º Se acuerda que la sesión de prácticas a la que acudirá el grupo será la correspondiente a los martes de 15:30 a 17:20.
5º Se acuerda la fecha del próximo encuentro, 15 de octubre, para decidir aspectos más concretos del proyecto.
6º Se decide crear un grupo de mensajería Whatsapp para la comunicación de los miembros integrantes.

**Reunion 15 de Octubre de 2018**
Orden del día:
 1º Acuerdo de posibles opciones de subsistemas a elegir en la asignación que tendrá lugar en la sesión de presentación que tendrá lugar después de la presente reunión
 2º Acuerdo de conformación de una metodología de trabajo para el desarrollo del proyecto.
Acuerdos: 
 1º Tras debatir las posibles opciones se llega al acuerdo de intentar adquirir en la medida de lo posible el desarrollo del subsistema relacionado con la parte de cabina.
 2º Acudir a la siguiente sesión de presentación de subsistemas e intentar encarecidamente adquirir la parte del subsistema de cabina.
 3º Elaborar la metodología que se seguirá en el desarrollo del proyecto.


**Reunion 7 de Noviembre de 2018**
Orden del día:
1º Acuerdo de en qué consistirá nuestro proyecto. 
2º Planificación del milestone. 
Acuerdos: 
1º Tras debatir las posibles opciones se llega al acuerdo de crear un Bot para Telegram en que los usuarios de Decide puedan votar. 
2º Debido a la carga de trabajo de las Jornadas y otras asignaturas, se decide que para el día 27 simplemente tengamos preparado el repositorio personal de trabajo del código y preparada la documentación de gestión de código e incidencias.

### Milestone 2:Taller de Automatización
Finalización Dia 17 de Diciembre de 2018.

**Reunion 28 de Noviembre de 2018**

Orden del día:
1º Discutir el feedback recibido en la defensa del M1 
2º Planificación del Milestone. 
Acuerdos: 
1º Complementar la guía sobre la gestión de código e issius con la información recibida. 
2º Se decide no implementar ningún código definitivo hasta recibir respuesta a los issius creado en los repositorios de los módulos con los que nos integraremos, se decide por ello crear actividades falsas cómo que el Bot pueda contar chistes para practicar y aprender como funciona Decide, así como practicar con travis y heroku.

### Milestone 3:Entrega y defensa de proyectos
Finalización Dia 14 de enero de 2019.

**Reunion 18 de Diciembre de 2018**

Orden del día:
1º Discutir el feedback recibido en la defensa del M2
2º Planificación del M3.
Acuerdos: 
1º Se decide empezar a implementar código del proyecto y presionar al resto de módulos a que nos pasen los métodos necesarios para poder integrar la cabina con sus módulos. 
2º Se decide empezar a con la acción de Login del Bot ya que algo que se puede implementar utilizando únicamente la API de Decide y no se depende tanto de otros módulos.
3º Se decide implementar las acciones necesarias según los distintos módulos nos contesten a los issius con los métodos pedidos. 
4º Se decide implementar varias acciones, como votar en un voting en concreto, recibir un listado de votings que sea candidato, etc..

**Reunion 11 de enero de 2018**

Orden del día:
1º Acuerdo de acciones a tener en cuenta de cara a la inminencia del Milestone 3

Acuerdos: 
1º Tras deliberar sobre el estado incompleto del desarrollo del proyecto ante la inminente entrega correspondiente al Milestone 3, debido a la acumulación de trabajo de otras asignaturas que ha imposibilitado a varios módulos de Decide poder tener el proyecto al día, se acuerda asistir a dicha sesión de defensa con la intención de comunicar que el estado de la entrega es incompleto y que se realizará para la fecha correspondiente al Milestone 4.

###Milestone 4:Mejoras
Finalización Dia 31 de enero de 2019.

**Reunion 15 de enero de 2018**

Orden del día:
1º Discutir el feedback recibido en la defensa del M3
2º Planificación del M4.

Acuerdos: 
1º Se decide hacer caso a los consejos dados por el profesorado respecto a nuestras ideas y aceptar que hemos cumplido con nuestra parte de querer integrarnos con otros módolos al haber creado los issius en el pasado, por lo que deberíamos de centrarnos en terminar nuestro código.
2º Se decide utilizar la wiki del repositorio de nuestro código para entregar la documentación necesaria y pedida por el profesorado.
3º Gracias a la entrega del M3 muchos módulos han acabado varios de los métodos necesarios para nosotros, por ello se empezará a implementar todas las acciones restantes del bot con la mayor brevedad que nos permita la carga de los exámenes del cuatrimestre.
4º En caso de que para el dia de la entrega no se tuviese los métodos necesarios, utilizaremos métodos auxiliares creados por nosotros para evitar que el Bot falle de forma critica por alguna acción.

## Entorno de desarrollo:
El bot se implementa en Java y utiliza Maven para la gestión de dependencias, por lo que cualquier IDE que soporte estas tecnologías es suficiente. Nosotros utilizamos Eclipse 2018‑09. Sólo es necesario clonar el proyecto y ejecutarlo como aplicación de Spring Boot desde CabinaTelegramApplication.java

## Gestión de incidencias:
Se utilizan issues de github tanto para los bugs que se han encuentrado como para definir nuevas funcionalidades a implementar. 

Se le ha dado gran relevancia a la creación de issues siempre que ha aparecido una idea o bug, aunque su autor trabajara en ella directamente. Así todos los desarrolladores pueden comprobar fácilmente el estado del proyecto y encontrar tareas en las que trabajar.

En cada issue, los commits hacen referencia a la misma mediante el código de issue. Por ejemplo "Implementado cliente REST #7" hace referencia a la issue #7, y "Arreglado bug en la votación fixes #14" cerraría la issue al hacer commit (Closing issues using keywords). Esto ayuda a los demás desarrolladores a ver el progreso de la issue.

## Gestión de depuración:
Los errores que han ido surgiendo en el código de master se han corregido siguiendo el siguiente procedimiento:
1. Crear una rama desde master que se llame hotfix-XXXXXX (por ejemplo, hotfix-nullpointer-votacion)
2. Arreglar el error, commiteando a nuestra rama.
3. Traer los cambios que hayan ocurrido en master a nuestra rama. Comprobar que la aplicación funciona correctamente.
4. Hacer merge de nuestra rama a master.

## Gestión del código fuente:
Para desarrollar la aplicación, hemos utilizado un sistema de ramas para organizar los commits al repositorio. 

Hay dos ramas permanentes, master (producción) y develop (desarrollo). La rama master es la que se despliegua automáticamente al recibir cambios, y representa la versión actual de la aplicación. La rama develop contiene los cambios pendientes de pasar a master.
Para desarrollar una nueva funcionalidad se ha llevado a cabo el siguiente procedimiento:
1.Crear una rama desde develop que se llama feat-XXXXXX (por ejemplo, feat-restclient)
2.Desarrollar los cambios, haciendo commits en nuestra rama. 
3.Traer los cambios que hayan ocurrido en develop a nuestra rama, comprobando que la aplicación funciona correctamente.
4.Hacer merge de nuestra rama a develop.

Para pasar los cambios de la rama "develop" a la rama de "master" se ha seguido el esquema que se ilustra a continuación:
![Esquema de estructuras de ramas](https://raw.githubusercontent.com/DecideIO-Cabina/decide-io-telegram/master/doc/img/gitflow.png)

## Gestión de la construcción e integración continua:

La construcción de nuestro bot se realiza mediante Maven. La integración continua que hacemos es con Travis CI. El fichero `.travis.yml` contiene todos los comandos Maven para instalar el proyecto en remoto. Primero se instala el proyecto y luego ejecuta los tests, independientemente de la rama en la que se encuentre. Si se está en la rama `master` se ejecutará además la fase deploy que desplegará, si no hay errores, el proyecto en Heroku con el comando `mvn clean verify`.  

## Gestión de liberaciones, despliegue y entregas:
Cuando se va acercando la fecha de los diferentes milestones se procura que la rama `master` esté actualizada con los cambios de `develop`. Los despliegues se hacen automáticamente desde esta rama gracias a Travis y el plugin Maven para desplegar en Heroku.

## Mapa de herramientas:

![Mapa de herramientas](https://raw.githubusercontent.com/DecideIO-Cabina/decide-io-telegram/master/doc/img/MapaHerramientas.png)

Las herramientas que hemos usado para la configuración del proyecto han sido:  

- Git/GitHub: Hemos trabajado con Git para la gestión del código fuente. Todo el trabajo de los miembros del equipo se ha subido a GitHub regularmente para integrar los cambios. El repositorio de GitHub está configurado para que aplique las tareas de Travis.

- Travis CI: Para la Integración Continua del proyecto. El fichero `.travis.yml` contiene los comandos maven para ejecutar los tests y despliegue.

- Maven: Al ser un proyecto Java, nos hemos apoyado en Maven para las dependecias y el empaquetado de nuestra aplicación Spring. Además se ha configurado el plugin `spring-boot-maven-plugin` que ayuda en el despliegue de la aplicación en Heroku.

- Heroku: Es donde desplegamos la aplicación.

## Ejercicio de propuesta de cambio

El cambio que vamos a documentar es el de traducir el cifrado de Decide a Java, para que el bot pueda votar ya que la llamada `/store/` que guarda el voto, espera un JSON con el voto cifrado.

1. Se crea una nueva funcionalidad pulsando el botón `New issue` > `Nueva funcionalidad`.
2. Creamos una rama en nuestro repositorio local desde la rama develop. Esta rama pasará a llamarse `feat-crypto`.
3. Se empieza a codificar el algoritmo como una nueva clase `Cipher.java`. Esta clase contendrá el método `encrypt(p,g,y,msg)` y devuelve `alpha` y `beta`, que representa el voto correctamente cifrado según el algoritmo ElGamal.
4. Cuando ha terminado la codificación y se hayan hecho las correspondientes pruebas, se procederá a hacer un push a GitHub y en local un merge de la rama `feat-crypto` a la rama `develop`.
5. Mientras se prueban los cambios en la rama `develop`, automáticamente al haber hecho push, Travis ejecuta los tests.
6. Tras ver que los tests pasan y en `develop` todo funciona, se hace push de la rama `develop` a GitHub. Travis ejecutará de nuevos los tests de esta rama.
7. Al pasar los tests, se ha completado la integración con el equipo y se hace el merge `develop` a `master`.
8. A parte de ejecutar los tests, Travis detecta que tiene que ejecutar la fase de despliegue y corre el comando para desplegar a Heroku.
9. Se procede a eliminar la rama `feat-crypto` ya que el cambio se ha completado exitosamente.

## Conclusiones y trabajo futuro:

El desarrollo del bot ha sido una experiencia interesante. Todos los miembros coincidimos que nos hemos sentido motivados por este desarrollo ya que propone un enfoque distinto al de un sistema de información que acostumbramos a desarrollar. Por otra parte, también ha sido un trabajo más costoso de lo normal ya que hemos tenido que investigar mucho sobre la API de Telegram en Java.  

El trabajo se podría ampliar dejando al usuario votar desde el bot. Cosa que no se permite porque habría que integrar la librería de cifrado. O también mostrar gráficos más sofisticados de las respuestas de una votación.  

Por último, cabe destacar que hemos sufrido retrasos en parte por falta de comunicación con los otros grupos en determinados momentos del curso. No era fácil hacer que los demás grupos nos proporcionaran una API que nuestro bot pudiese consumir.