![](https://github.com/nachocru/2020-2021-LTAW-Practicas/blob/main/P0/wiki/portada.jpg)

# Wiki de la práctica 1 de la asignatura LTAW de la URJC 2020-2021

### Bienvenidos a la Wiki de la práctica 1  
En esta wiki explicaremos cómo usar e implementar una tienda con node.js.

# Contenido
* [Documentación técnica](#Documentación-técnica)
* [Manual de usuario](#Manual-de-usuario)
* [Mejoras](#Mejoras)

# Documentación técnica

Dentro de esta práctica encontramos varias carpetas, de las cuales la única que nos interesa  
es la de tienda, ya que las otras corresponden con ejercicios de sesiones de laboratorio. 

Dentro de esta carpeta nos encontramos los siguientes archivos:

* **home.html**: *Página estática de nuestra pantalla de inicio en la tienda*  
* **error.html**: *Página estática de nuestra pantalla de error*   
* **ls.html**: *Página estática de nuestra pantalla de listado* 
* **styles**: *Carpeta con todos los ficheros de estilos*
  * **error.css**
  * **home.css**
  * **product-detail.css**
* **product_images**: *Carpeta con todas las fotos usadas en la práctica*
* **product_details.html**: *Carpeta con todas las páginas estáticas de los productos*

Vamos a dividir la explicación de la parte técnica entre front y back:

## Front

Para la parte del front hemos hecho uso principalmente de páginas html con sus respectivos ficheros css.
En la *head* de cada fichero html deberemos poner algo así:
```html
<head>
    <meta charset="utf-8">
    <title>La tienda de Nacho</title>
    <link rel="stylesheet" href="styles/home.css">
</head>
```
Esto indica que se trata de un fichero codificado en utf-8, el título de la página y su fichero de estilos.
Las diferentes páginas estáticas se han realizado con el típico formato de contenedores anidados, pero  
hemos implementado 2 funciones que dotan a la práctica de un aspecto visual muy logrado.
El primero de ellos se encuentra dentro de la página de inicio: **hhome.html**. Cada uno de los productos  
mostrados en la tienda están contenidos en una card como la siguiente:
```html
            <div class="viewport" href="product_details.html/catan-detail.html">
                <div class="flip-card">
                    <div class="card-front">
                        <p>Catán<br> 36,99 €
                        </p>
                        <img class="product_img" src="product_images/catan.jpg">
                    </div>
                    <div class="card-back">
                        <a class="card-link" href="product_details.html/catan-detail.html">Saber más...</a>
                        <img class="product_img" src="product_images/catan-back.jpeg">
                    </div>
                </div>
            </div>

            <div class="viewport">
                <div class="flip-card">
                    <div class="card-front">
                        <p>Zombicide<br> 89,99 €
                        </p>
                        <img class="product_img" src="product_images/zombicide.png">
                    </div>
                    <div class="card-back">
                        <a class="card-link" href="product_details.html/zombicide-detail.html">Saber más...</a>
                        <img class="product_img" src="product_images/zombicide-back.png">
                    </div>
                </div>
            </div>
```
Esto divide a las tarjetas en 2 partes. 
 - Una parte frontal que estará activa or defecto.
 - Una parte frontal que estará activa cuando el ratón pase sobre la tarjeta.

La transición entre una y otra la conseguimos por medio de las siguientes clases, que incluirán una animación  
como si la carta estuviera rotando:
```css
.flip-card .card-back {
    -moz-transform: rotateY(-180deg);
    -webkit-transform: rotateY(-180deg);
    transform: rotateY(-180deg);
    z-index: 800;
}
.flip-card:hover .card-front {
    -moz-transform: rotateY(180deg);
    -ms-transform: rotateY(180deg);
    -webkit-transform: rotateY(180deg);
    transform: rotateY(180deg);
    -moz-transform: perspective(300) rotateY(180deg);
    -webkit-transform: perspective(300) rotateY(180deg);
    transform: perspective(300) rotateY(180deg);
}
```

La otra implementación destacada desde la parte de front se sitúa dentro de las páginas de detalle de los productos  
(que son todas iguales con los datos relativos a cada producto).
En concreto hemos implementado un carrusel con las imágenes del producto, en el que se puede pinchar para ver  
distintas imágenes del producto elegido. El código html es el siguiente:
```html
                <div class="slide-inner">
                    <input class="slide-open" type="radio" id="slide-1" name="slide" aria-hidden="true" hidden="" checked="checked">
                    <div class="slide-item">
                        <img src="../product_images/virus.jpg">
                    </div>
                    <input class="slide-open" type="radio" id="slide-2" name="slide" aria-hidden="true" hidden="">
                    <div class="slide-item">
                        <img src="../product_images/virus-back.png">
                    </div>
                    <label for="slide-2" class="slide-control prev control-1">‹</label>
                    <label for="slide-2" class="slide-control next control-1">›</label>
                    <label for="slide-1" class="slide-control prev control-2">‹</label>
                    <label for="slide-1" class="slide-control next control-2">›</label>
                    <ol class="slide-indicador">
                        <li>
                            <label for="slide-1" class="slide-circulo">•</label>
                        </li>
                        <li>
                            <label for="slide-2" class="slide-circulo">•</label>
                        </li>
                    </ol>
                </div>
```
Nos fijamos en como hemos dotado a cada imagen con un cierto id, al cual se llamará cuando pulsemos en las flechas para pasar a la imagen previa o siguiente y a los puntitos que se meustran la parte inferior del navegador. Esta lógica nos consigue un efecto muy  
interesante y dota a la tienda de un aspecto muy profesional.
El resto del contenido de las páginas estáticas y de estilos son meramente subjetivos para adaptar la interfaz de la tienda  
a un estilo sencillo y agradable para el usuario.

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