## Práctica 3

![](https://github.com/jabejarano/LTAW-Practicas/blob/main/P0/wiki/Presentación%20de%20Finanzas%20Informe%20Finanzas%20Patrones%20Abstractos%20Minimalista%20Negro%20Blanco%20y%20Verde%20Azulado.png)


### ÍNDICE 
* [Documentación Técnica](https://github.com/jabejarano/LTAW-Practicas/wiki/Práctica-3:-CHAT#Documentación-Técnica)
  * [Servidor Web (back end)](https://github.com/jabejarano/LTAW-Practicas/wiki/Práctica-3:-CHAT#Servidor-Web)
  * [Front End](https://github.com/jabejarano/LTAW-Practicas/wiki/Práctica-3:-CHAT#Front-End)
* [Mejoras](https://github.com/jabejarano/LTAW-Practicas/wiki/Práctica-3:-CHAT#mejoras)
* [Manual de Usuario](https://github.com/jabejarano/LTAW-Practicas/wiki/Práctica-3:-CHAT#manual-de-usuario)
* [Autor](https://github.com/jabejarano/LTAW-Practicas/wiki/Práctica-3:-CHAT#autor)
* [Licencia](https://github.com/jabejarano/LTAW-Practicas/wiki/Práctica-3:-CHAT#licencia)


## Documentación Técnica
### Servidor web (back end)
Para programar el servidor web he utilizado node.js, lo primero que hace el servidor es requerir los módulos que vamos a utilizar:
* http
* express
* colors
* socket.io

Después declaramos el puerto donde va a escuchar el servidor, en este caso el puerto 8090. Inicializamos a 0 la variable "User" y  También con express creamos una aplicación web "const app = express();", Crea el servidor de websockets, asociado al servidor http.

A continuación, está definido el punto de entrada de la aplicación web, el archivo "chat.html" dentro de la carpeta "public". Esta carpeta contiene ficheros estáticos. Después con "io.on('connect', (socket)" creamos en Evento "Nueva conexión", se imprimirá por la terminal en amarillo "Nueva conexión"  y cada vez que se realice este evento se sumará 1 a la variables "user" para llevar la cuenta de cuántos usuarios están conectados.

También hay 2 mensajes que van a recibir todos los usuarios, *"Bienvenido al chat"* lo recibirá todo usuario nada más conectarse al chat junto con *"Nuevo usuario conectado"*, si ya había usuarios conectados en el chat recibirán *"Nuevo usuario conectado"* cada vez que se conecte un usuario nuevo (este mensaje lo recibirán todos los usuarios siempre).

Por último, el programa diferencia cuando un usuario escribe un mensaje que se reenviará al resto de usuario y cuando y cuando un usuario escribe un comando solicitando información. Se analiza el mensaje recibido y si empieza por **"/"** el programa entenderá que es un comando y el mensaje de respuesta solo irá dirigido al usuario que ha escrito el comando, los diferentes comandos son:

* **/help**: Mostrará una lista con todos los comandos soportados
* **/list**: Devolverá el número de usuarios conectados
* **/hello**: El servidor nos devolverá el saludo
* **/date**: Nos devolverá la fecha

El resto de mensjaes que no sean comandos sí los re-enviará a los participantes del chat.


### Front End
Está formado por los archivos *chat.html* y *diseño-chat.css*, los dos archivos son bastantes básicos ambos están en la carpeta public junto con las fuentes de letra y *chat-cliente.js*.

## Mejoras
No he implementado mejoras

## Manual de usuario. 
Para ejecutar el chat en local debemos seguir los siguientes pasos:
1. Descargar Node.js
2. Descargar los archivos usados en este práctica
   * Descargar los archivos usados para el chat que se encuentran en la siguiente carpeta --> [Carpeta chat](https://github.com/jabejarano/LTAW-Practicas/tree/main/P3)
3. Descargar los módulos necesarios para crear el chat, mediante los siguientes comandos
   * npm i websocket
   * npm i colors
   * npm i express
   * npm i socket.io
Estos comandos tenemos que implementarlos en la terminal integrada en la carpeta descargada anteriormente
4. Lanzamos el servidor web con node
   * En la misma terminal ejecutamos el siguiente comando: *node chat-server.js*
5. Abrimos un navegador
   * Abrimos un navegador e introducimos la url del localhost en el puerto 8090, ya que es el puerto donde está escuchando el servidor:localhost:8090]

   **¡¡CHAT CARGADO!!**

## Autor
[José Antonio Bejarano Sigüenza](https://github.com/jabejarano)
## Licencia
![](https://github.com/jabejarano/LTAW-Practicas/raw/main/P0/wiki/Captura%20de%20pantalla%202022-02-07%20a%20las%2013.19.26.png)