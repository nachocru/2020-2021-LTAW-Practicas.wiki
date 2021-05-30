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

La parte de **back** y front relativa al chat no se ha modificado respecto a la práctica anterior. Las páginas estáticas son las mismas y el funcionamiento y lógicas también. Sin embargo hemos añadido la tecnología de Electron, con su interfaz gráfica incluida. Distinguimos 3 apartados principales:

## Interfaz gráfica
Es la que se encuentra en el fichero **index.html** y será la interfaz que veemos al lanzar nuestra aplicación Electron. Esta es la parte del body de nuestro fichero:
```html
<body>
    <h1>HOME CHAT (Server)</h1>
    <div class="container">
        <div class="info">
            <hr>
            <h2>Información:</h2>
            <ul>
                <li>Arquitectura: <span id="info1" class="blue"></span> </li>
                <li>Plataforma: <span id="info2" class="blue"></span></li>
                <li>Directorio: <span id="info3" class="blue"></span></li>
                <li>Versión de node: <span id="info4" class="blue"></span> </li>
                <li>Versión de Electron: <span id="info5" class="blue"></span></li>
                <li>Versión de Chrome: <span id="info6" class="blue"></span></li>
            </ul>
            <h2>Usuarios conectados:</h2>
            <div class="users">
                <span id="info8" class="blue"></span>
            </div>
            <h2>Dirección IP:</h2>
            <span id="URL" class="blue"></span>
        </div>

        <div class="info">
            <hr>
            <h2>Pruebas</h2>
            <p> <input type="button" value="Enviar un mensaje a los usuarios" id="btn_test"> </p>
            <h2>Mensajes:</h2>
            <div class="" id="display"></div>
        </div>

    </div>


</body>

</html>
```
Destacamos como los distintos apartados de información tienen diferentes ids sobre las que se cargará la información que devuelva el servidor.

## Fichero con el proceso de renderizado

Se encuentra en el fichero **index.js** y este es su contenido:
```javascript
const electron = require('electron');

console.log("Hola desde el proceso de la web...");

//-- Obtener elementos de la interfaz
const btn_test = document.getElementById("btn_test");
const display = document.getElementById("display");
const info1 = document.getElementById("info1");
const info2 = document.getElementById("info2");
const info3 = document.getElementById("info3");
const info4 = document.getElementById("info4");
const info5 = document.getElementById("info5");
const info6 = document.getElementById("info6");
const info7 = document.getElementById("info7");
const URL = document.getElementById("URL");
const QR = document.getElementById("QR");
const print = document.getElementById("print");

//-- Acceder a la API de node para obtener la info
//-- Sólo es posible si nos han dado permisos desde
//-- el proceso princpal
info1.textContent = process.arch;
info2.textContent = process.platform;
info3.textContent = process.cwd();
info4.textContent = process.versions.node;
info5.textContent = process.versions.electron;
info6.textContent = process.versions.chrome;

// -- Cuando apretamos el botón enviamos a todos los usuarios del chat un mensaje
btn_test.onclick = () => {
    console.log("Botón apretado!");
    electron.ipcRenderer.invoke('test', "Hola desde el Home Chat Server!");
}

// -- Recibir los usuarios conectados al chat
electron.ipcRenderer.on('users', (event, message) => {
    console.log("Recibido: " + message);
    info8.textContent = message;
});

// -- Los usuarios del chat escriben algún mensaje
electron.ipcRenderer.on('message', (event, message) => {
    console.log("Recibido: " + message);
    display.innerHTML += '<p class="messages">' + '> ' + message + '</p>';
});

// -- Los usuarios del chat escriben algún mensaje
electron.ipcRenderer.on('url', (event, message) => {
    URL.innerHTML = '<a href="' + message + '">' + message + '</a>';
});
```
En este fichero es donde se producen básicamente la sustitución de los ids obtenidos del fichero html por la información que devuelve el servidor, mediante el método *textContent* o el *innerHTML*. En este fichero también recibiremos mensajes del servidor identificados con cierto nombre. Por ejemplo en este fragmento
```javascript
electron.ipcRenderer.on('users', (event, message) => {
    console.log("Recibido: " + message);
    info8.textContent = message;
});
```
recibiremos los mensajes identificados con la palabra *users* correspondiente con el número de seguidores conectados al chat.
Además tenemos un botón de pruebas que nos permite enviar un mensaje al servidor con el método *electron.ipcRenderer.invoke*

## Proceso principal

Es el fichero que se lanza cuando arrancamos la aplicación electron y se encuentra en el **main.js**. 
Vamos a destacar la parte relativa a electron ya que la lógica de gestión de mensajes por websockets es idéntica a la implementada en la práctica 3. Lo primero que debemos hacer es cargar el módulo de electron y definir la variable para acceder a la ventana principal. Estableceremos el punto de entrada a la aplicación electron definiendo un ancho y un alto de la ventana y finalmente cargaremos la interfaz gráfica y enviaremos información del número de usuarios conectados y de la url de entrada al chat.
```javascript
//-- Cargar el módulo de electron
const electron = require('electron');

console.log("Arrancando electron...");
const url = 'http://' + ip.address() + ':' + PUERTO + '/public/home.html';

//-- Variable para acceder a la ventana principal
//-- Se pone aquí para que sea global al módulo principal
let win = null;

//-- Punto de entrada. En cuanto electron está listo,
//-- ejecuta esta función
electron.app.on('ready', () => {
    console.log("Evento Ready!");

    //-- Crear la ventana principal de nuestra aplicación
    win = new electron.BrowserWindow({
        width: 800, //-- Anchura 
        height: 800, //-- Altura

        //-- Permitir que la ventana tenga ACCESO AL SISTEMA
        webPreferences: {
            nodeIntegration: true,
            contextIsolation: false
        }
    });

    //-- Cargar interfaz gráfica en HTML
    win.loadFile("index.html");
    win.webContents.send('users', users);
    win.webContents.send('url', url);
});
```

Cada vez que se reciben mensajes por parte de los usuarios del chat se enviarán a la interfaz de nuestra aplicación electron mediante ```win.webContents.send('message', msg);``` que con el identificador *message* el fichero **index.js** sabrá cómo tratarlo.
También cada vez que se recibe un mensaje desde la interfaz de electron se lo reenviaremos a todos los usuarios del chat.
```javascript
electron.ipcMain.handle('test', (event, msg) => {
    console.log("-> Mensaje: " + msg);
    // Reenviar a todos los usuarios del chat
    io.send(msg);
});
```

# Manual de usuario
Hola electronófilo!! A continuación te explicaremos los pasos a seguir para disfrutar al máximo de esta maravillosa aplicación.
1. En primer lugar descarga el repositorio correspondiente a este chat.
2. Para poder ejecutar el programa, necesitará instalar los módulos necesarios de los que depende.  
Para ello ejecute *npm install* en una terminal dentro del repositorio del chat.
3. Ya tiene todo listo para ejecutar el programa, ahora escriba npm start y se lanzará nuestra aplicación electron con la interfaz gráfica.
En esta interfaz observará información relativa al sistema así como el número de usuarios conectados al chat y la dirección IP que nos da acceso al chat como usuario.
4. Si copiamos esta dirección y la pegamos en un navegador que esté conectado a la misma red wifi, ya sea en un ordenador, móvil, tablet...; estaremos en nuestro punto de entrada al chat.
5. Se le mostrará su pantalla de acceso al chat, para poder entrar deberá seleccionar un nombre de usuario con  
el que se le reconocerá en el chat y un color para personalizar los mensajes de su chat en inglés. 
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
10. Volviendo a la interfaz de nuestra aplicación electron, también se nos irán mostrando todos los mensajes que envíen los usuarios del chat, a excepción de los comandos especiales explicados anteriormente.
11. Por último, tenemos un botón de pruebas para enviar desde este servidor un mensaje a todos los usuarios que están activos en el chat saludándoles.
12. Ya eres el máster de los chats! No hay usuario que se te resista!!

# Mejoras
Como mejoras para esta práctica se han añadido las siguientes:
- Información extra del sistema como la arquitectura, la máquina o el directorio.