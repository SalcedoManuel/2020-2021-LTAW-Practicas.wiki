![](https://github.com/SalcedoManuel/2020-2021-LTAW-Practicas/blob/main/P3_Portada.JPG)

# Índice

* [Funcionamiento](https://github.com/SalcedoManuel/2020-2021-LTAW-Practicas/wiki/Pr%C3%A1ctica-3:-Websockets#mejoras)

* [Mejoras](https://github.com/SalcedoManuel/2020-2021-LTAW-Practicas/wiki/Pr%C3%A1ctica-3:-Websockets#mejoras)


# Funcionamiento

Para poder acceder al Chat de temática clásica se necesita activar el servidor node server.js y para visualizarlo en el navegador el localhost (http://127.0.0.1:9000/)

El funcionamiento es muy sencillo, se envían desde el navegador al servidor los mensajes y este los difunde a todos los usuarios conectados.

![](https://github.com/SalcedoManuel/2020-2021-LTAW-Practicas/blob/main/P3/wiki/s1.JPG)

El cliente a su vez tendrá a su disposición unos comandos con los que interactuar con el servidor sin llegar este a mostrar por el terminal la información.
* Los comandos son los siguiente:

   * **/help**: Muestra la lista con los comandos soportados
   * **/list**: Devolverá el número de usuarios conectados
   * **/hello** El servidor nos devolverá el saludo
   * **/date**  Nos devolverá la fecha
   * **/clean** Limpia todo el display

* El servidor a su vez mostrará por el terminal las conexiones entre distintos usuarios.


# Mejoras

Avisará al usuario que ha entrado un nuevo "senador" al chat.