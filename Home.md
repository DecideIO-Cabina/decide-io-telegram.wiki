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
//TODO

## Planificación del proyecto:
//TODO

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