![](https://github.com/nachocru/2020-2021-LTAW-Practicas/blob/main/P0/wiki/portada.jpg)

# Wiki de la práctica 4 de la asignatura LTAW de la URJC 2020-2021

### Bienvenidos a la Wiki de la práctica 4  
En esta wiki explicaremos cómo adaptar nuestro chat de la práctica 3 a una aplicación de Electron.

# Contenido
* [Documentación técnica](#Documentación-técnica)
* [Manual de usuario](#Manual-de-usuario)
* [Mejoras](#Mejoras)

# Documentación técnica

Dentro de esta práctica se encuentran varias carpetas, de las cuales la única que nos interesa  
es la de chat, ya que las otras corresponden con ejercicios de sesiones de laboratorio. 

Dentro de esta carpeta nos encontramos los siguientes archivos:

* **gitignore**: *Fichero que omite que se suban los módulos de node*  
* **index.html**: *Fichero con nuestra interfaz gráfica de Electron*
* **index.css**: *Fichero con los estilos de la página de Electron*
* **index.js**: *Fichero con el proceso de renderizado* 
* **main.js**: *Proceso principal que toma el control al arrancar la aplicación electron*     
* **package-lock.json**: *Con las dependencias del programa* 
* **package.json**: *Con la información del proyecto*
* **public**: *Carpeta con los ficheros estáticos*
  * **background.png**: *Imagen de fondo del chat*
  * **chat-client.js**: *Cliente js que atenderá las peticiones de los usuarios*
  * **chat.html**: *Página estática de nuestro chat*
  * **chat.css**: *Página de estilo de nuestro chat*
  * **home.html**: *Página estática de nuestra pantalla de inicio*
  * **home.css**: *Página de estilo de nuestra pantalla de inicio*


## Front

Inicialmente tenemos la página de inicio llamada **home.html**, que será la que se cargue al escribir en el  
navegador la dirección de nuestro localhost seguido del puerto donde escucha el servidor.

Esta será una página normal html cuyos estilos están definidos en el fichero **home.css** también en la carpeta public  
mediante ```<link rel="stylesheet" href="home.css">```

Dentro del body de este fichero, lo que tenemos principalmente es un formulario para que el usuario introduzca  
el nombre de usuario con el que quiere acceder al chat y el color con el que quiera visualizar sus mensajes.

El formulario lo obtenemos mediante el código:
```html
        <form action="/procesar" method="get" class="form">
            Nombre de usuario:
            <input type="text" name="name" />
            <p></p>
            Color (yellow, green, blue, red... black default)
            <input type="text" name="color" />
            <p></p>
            <input type="submit" value="Entrar al chat" />
        </form>
```
donde /procesar será la url de procesamiento que recibirá el servidor y de la cual extraerá los campos name y color  
definidos con inputs.

Aparte de la página de inicio, nos encontramos con la página del chat en si, contenida en el fichero **chat.html**.  
En este fichero **html** tenemos identificada su hoja de estilos en el fichero **chat.css** que definimos con:
```<link rel="stylesheet" href="chat.css">```  
Aparte, como en esta pantalla vamos a haceer uso de *websockets* y de un *cliente* que nos gestionará el envío  
y recepción de mensajes debemos añadir lo siguiente:
```html
    <!-- Cargar la biblioteca Socket.IO. Nos la debe entregar el servidor -->
    <script src="/socket.io/socket.io.js"></script>

    <!-- Cliente que usa los Sockets.io-->
    <script src="chat-client.js" defer></script>
```  
Dentro del cuerpo de este fichero nos encontramos el contenedor del chat:
```html
   <div class="content">

        <div class="title">
            <h2>Welcome to the chat</h2>
        </div>

        <div class="chat">
            <h3>Mensajes recibidos</h3>
            <div class="messages" id="display"></div>
            <input class="input" type="text" placeholder="Escribe aquí los mensajes..." autocomplete="off" id="msg_entry">
            <button>Enviar</button>
        </div>
    </div>
```
El contenedor de los mensajes del chat, comprendido en la clase div.messages tiene el siguiente estilo:
```css
div.messages {
    background-color: lightblue;
    height: 350px;
    overflow-y: scroll;
    padding-top: 20px;
    border-radius: 20px;
}
```
Con el parámetro *overflow-y: scroll* conseguimos que se produzca un scroll en los mensajes cuando  
el tamaño supera la altura del contenedor de los mensajes.

Por último vamos a comentar el fichero **chat-client.js**, que será el cliente que nos gestione el envío y  
recepción de mensajes. 
En primer lugar este fichero obtiene los elementos donde se escriben los mensajes y donde se van a mostrar en el chat  
para darles un tratamiento posteriormente. A continuación se crea el websocket para establecer la conexión con el servidor.
```javascript
//-- Elementos del interfaz
const display = document.getElementById("display");
const msg_entry = document.getElementById("msg_entry");

//-- Crear un websocket. Se establece la conexión con el servidor
const socket = io();
```

Cuando le damos al botón de enviar un mensaje o pulsamos enter, el cliente entrará en esta función:
```javascript
msg_entry.onchange = () => {
    // Obtenemos el nombre del usuario
    let params = window.location.search;
    let urlParams = new URLSearchParams(params);
    let name = urlParams.get('name');
    // Si contiene algún valor
    if (msg_entry.value)
        socket.send(name + ': ' + msg_entry.value); // Mandamos el mensaje junto con el nombre de usuario
    msg_entry.value = "";
}
```
Lo primero que hacemos será obtener de la url del navegador el nombre que el usuario ha elegido en el formulario inicial,  
para mandárselo al servidor junto con el mensaje mediante el *socket.send* (siempre y cuando este mensaje no esté vacío).  
Por otro lado, cuando se recibe un mensaje por parte del servidor, entraremos en la siguiente función:
```javascript
socket.on("message", (msg) => {
    // Recibimos mensaje del servidor
    // Obtenemos el color que ha elegido el usuario para su chat
    let params = window.location.search;
    let urlParams = new URLSearchParams(params);
    let color = urlParams.get('color');
    // Mostramos el mensaje en el chat
    display.innerHTML += '<p style="color:' + color + '" class="messages">' + '> ' + msg + '</p>';
});
```
Al igual que antes, primero obtenemos de la url el parámetro color para pintar los mensajes en su chat personalizado  
del color que haya seleccionado en el formulario. Por último añadimos en el display que habíamos obtenido del  
fichero html previamente el mensaje que nos devuelve el servidor, con el color indicado,

## Back

La parte de back o servidor se compone únicamente de un fichero, el **chat-server.js**.
Lo primero que debemos hacer es cargar las dependencias, definir una variable para el conteo de usuarios conectados,  
definir el puerto donde escuchará el servidor, crear la aplicación web, el servidor y el servidor de websockets:
```javascript
//-- Cargar las dependencias
const socket = require('socket.io');
const http = require('http');
const express = require('express');
const colors = require('colors');
const fs = require('fs');

var users = 0; // Contador con el número de usuarios conectados al chat

const PUERTO = 9000; // Puerto donde escuchamos

//-- Crear una nueva aplciacion web
const app = express();

//-- Crear un servidor, asosiaco a la App de express
const server = http.Server(app);

//-- Crear el servidor de websockets, asociado al servidor http
const io = socket(server);
```
Nuestro punto de entada a la aplicación nos redirigirá a la pantalla de home:
```javascript
app.get('/', (req, res) => {
    res.send(fs.readFileSync('./public/home.html', 'utf-8'));
});
```
Y cuando se reciba la url de procesamiento nos llevará a la sala del chat, donde se realizará la conexión de los websockets:
```javascript
app.get('/procesar', (req, res) => {
    res.send(fs.readFileSync('./public/chat.html', 'utf-8'));
});
```
Por último vamos a analizar la función principal de recepción de mensajes por parte del servidor:
```javascript
io.on('connect', (socket) => {

    users += 1;

    console.log('** NUEVA CONEXIÓN **'.yellow);
    io.send('Nuevo usuario conectado');
    socket.send('Bienvenid@ al chat de Nacho :)');
    //-- Evento de desconexión
    socket.on('disconnect', function() {
        users -= 1;
        console.log('** CONEXIÓN TERMINADA **'.yellow);
        io.send('Usuario desconectado');
    });

    //-- Mensaje recibido
    socket.on("message", (msg) => {
        // -- Comprobamos si es un comando
        if (msg.split(': ')[1].startsWith('/')) {
            switch (msg.split(': ')[1]) {
                case '/help':
                    socket.send('Estos son los comandos disponibles en la sala de chat:<br> /help: Donde se encuentra ahora, se muestra un menú con las posibles opciones del chat.<br> /list: Se mostrará el número de usuarios conectados al chat.<br> /hello: El chat le devolverá el saludo.<br> /date: Se mostrará la fecha actual.' + users);
                    break;
                case '/list':
                    socket.send('Usuarios conectados: ' + users);
                    break;
                case '/hello':
                    socket.send('Hola! Espero que estés teniendo una agradable conversación!');
                    break;
                case '/date':
                    var currentdate = new Date();
                    var datetime = "Hoy es " + currentdate.getDate() + "/" +
                        (currentdate.getMonth() + 1) + "/" +
                        currentdate.getFullYear() + " y son las " +
                        currentdate.getHours() + ":" +
                        currentdate.getMinutes() + ":" +
                        currentdate.getSeconds();
                    socket.send(datetime);
                    break;
                default:
                    // No hacer nada, tampoco se reenvía el mensaje.
                    break;
            }
        } else {
            console.log("Mensaje Recibido!: " + msg.blue);
            //-- Reenviarlo a todos los clientes conectados
            io.send(msg);
        }

    });

});
```
Cuando se produce una nueva conexión *(io.on)* se aumenta la variable de usuarios conectados en 1, se le envía  
un mensaje de saludo a ese usuario con *socket.send* y se avisa a todos los usarios de que hay uno nuevo conectado  
con io.send. De igual forma, cuando un usario se desconecta, realizamos los mismos pasos a la inversa.
Entraremos en socket.on cuando se reciba un mensaje, y tras quitarle la parte inicial correspondiente al nombre  
del usario mediante un split, comprobaremos si se trata de un mensaje o un comando que empieza por /. Si se trata  
de un mensaje normal, se reenvía a todos los usarios para que lo vean, pero si se trata de un comando especial  
solo se le enseñará al usuario que lo ha solicitado. Para el comando especial */date* hemos utilizado el método de javascript  
getDate para obtener la fecha actual, que se guardará en un formato Date. Posteriormente le iremos dando el formato que nos  
interesa extrayendo el mes, día, año, etc.

# Manual de usuario
Bienvenid@ cibernauta, a continuación deberá seguir los siguientes pasos para poder chatear!
1. En primer lugar descarga el repositorio correspondiente a este chat.
2. Para poder ejecutar el programa, necesitará instalar los módulos necesarios de los que depende.  
Para ello ejecute *npm install* en una terminal dentro del repositorio del chat.
3. Ya tiene todo listo para ejecutar el programa, ahora escriba npm start y se lanzará el servidor del chat.
4. Para acceder al chat, abra un navegador y escriba *localhost:9000* o bien *127.0.0.1:9000*.
5. Se le mostrará su pantalla de acceso al chat, para poder entrar deberá seleccionar un nombre de usuario con  
el que se le reconocerá en el chat y un color para personalizar los mensajes de su chat. 
Es importante que el nombre de los colores se escriban en inglés, ya sabes, este chat no tiene fronteras ;)
6. Cuando pulsas en el botón accederás al chat, en él se te mostrará un mensaje de bienvenida y se te avisará cuando un usuario  
nuevo se conecte o alguno existente se desconecte.
7. Ahora ya puedes escribir y enviar mensajes!! Ya sea pulsando en enter o bien pulsando en el botón de enviar.
8. Hay algunos comandos especiales a la hora de escribir en el chat:
  - /help, te mostrará los comandos especiales disponibles.
  - /list, e mostrará el número de usuarios que hay en el chat.
  - /hello, el chat te devolverá el saludo.
  - /date, se te mostrará la fecha y hra actuales.
9. Puedes iniciar tantas sesiones como quieras en distintas pestañas de navegador. De esta manera muchos usuarios se podrán
comunicar entre si!!

# Mejoras
Como mejoras para esta práctica se han añadido las siguientes:
- Posibilidad de identificar a los usuarios con un nombre de usuario.
- Posibilidad de personalizar el color de los mensajes del chat de cada usuario.