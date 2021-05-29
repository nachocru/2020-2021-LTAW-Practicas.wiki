![](https://github.com/nachocru/2020-2021-LTAW-Practicas/blob/main/P0/wiki/portada.jpg)

# Wiki de la práctica 3 de la asignatura LTAW de la URJC 2020-2021

### Bienvenidos a la Wiki de la práctica 3  
En esta wiki explicaremos cómo usar e implementar un chat con Websockets.

# Contenido
* [Documentación técnica](#Documentación-técnica)
* [Manual de usuario](#Manual-de-usuario)
* [Mejoras](#Mejoras)

# Documentación técnica

Dentro de esta práctica se encuentran varias carpetas, de las cuales la única que nos interesa  
es la de chat, ya que las otras corresponden con ejercicios de sesiones de laboratorio. 

Dentro de esta carpeta nos encontramos los siguientes archivos:

* **gitignore**: *Fichero que omite que se suban los módulos de node*  
* **chat-server.js**: *Seervidor de nuestro chat*   
* **package-loock.json**: *Con las dependencias del programa* 
* **package.json**: *Con la información del proyecto*
* **public**: *Carpeta con los ficheros estáticos*
  * **background.png**: *Imagen de fondo del chat*
  * **chat-client.js**: *Cliente js que atenderá las peticiones de los usuarios*
  * **chat.html**: *Página estática de nuestro chat*
  * **chat.css**: *Página de estilo de nuestro chat*
  * **home.html**: *Página estática de nuestra pantalla de inicio*
  * **home.css**: *Página de estilo de nuestra pantalla de inicio*

Vamos a dividir la explicación de la parte técnica entre front y back:

## Front

Inicialmente tenemos la página de inicio llamada **home.html**, que será la que se cargue al escribir en el  
navegador la dirección de nuestro localhost seguido del puerto donde escucha el servidor.

Esta será una página normal html cuyos estilos están definidos en el fichero **home.css** también en la carpeta public  
mediante ```html 
<link rel="stylesheet" href="home.css"> 
```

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

Por último vamos a comentar el fichero 

### Formación
* **Bachillerato de ciencias** *20iante el código 15-2017*  
* **Estudiante de ISAM** *2017-act*  
* **Curso monitor de ocio y tiempo libre** *2017* o 

### Experiencia laboral
* **Monitor de ocio y tiempo libre** *2018-act*  
* **Desarrollador web en Armadillo Amarillo** *2020-act*  

### Aficiones

| Afición | Nivel de obsesión |
|-------|------|
|   Música   |   70/100  |
|   Escape room   |   80/100 |
|   Juegos de mesa  |   10000/100 |

### Soft skills
1. Proactividad
2. Trabajo en equipo
3. Innovación
4. Creatividad

### Hard skills
| Programa | Nivel de manejo | "Horas de vuelo" | Número de aplicaciones realizadas|
|-------|------|------|------|
|   Ionic   |   Alto  |   100 |  2  |
|   Kotlin   |   Medio |   50  |  1   |
|   Javascript  |   Muy alto |  200  |  3 |

### Redes sociales
[Canal de youtube](https://www.youtube.com/channel/UCLuhN7xFNDnYfAtoUunxCcg)  
[Instagram](https://www.instagram.com/callatenacho/)   
![](https://github.com/nachocru/2020-2021-LTAW-Practicas/blob/main/P0/wiki/canal_youtube.png)  
 

# Descripción técnica del equipo

* **Portátil Lenovo Ideapad 330**

| Carácterística | - |
|-------|------|
|   Tamaño de pantalla   |   15.6"  |
|   Capacidad de disco duro   |   128GB |
|   Memoria Ram  |  8GB |
|   Procesador  |  Intel Core i5 |
 
* **Ratón logitech B100**
* **Tablet Samsung Galaxy Tab**

| Carácterística | - |
|-------|------|
|   Tamaño de pantalla   |   10.1"  |
|   Memoria  |   32GB |
|   Color  |  Negro |

* **Visual Studio code**
* **Node Js**


# Enlaces
[Asinatura LTAW en abierto](https://github.com/myTeachingURJC/2020-2021-LTAW/wiki)

[Documentación nodeJS](https://nodejs.org/es/docs/)

# Licencia

![](https://github.com/nachocru/2020-2021-LTAW-Practicas/blob/main/P0/wiki/license.png)