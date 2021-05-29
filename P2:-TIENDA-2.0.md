![](https://github.com/nachocru/2020-2021-LTAW-Practicas/blob/main/P0/wiki/portada.jpg)

# Wiki de la práctica 2 de la asignatura LTAW de la URJC 2020-2021

### Bienvenidos a la Wiki de la práctica 2  
En esta wiki explicaremos cómo usar y mejorar la tienda implementada en la práctica 1 para añadir interactividad con el usuario.

# Contenido
* [Documentación técnica](#Documentación-técnica)
* [Manual de usuario](#Manual-de-usuario)
* [Mejoras](#Mejoras)

# Documentación técnica

Dentro de esta práctica encontramos varias carpetas, de las cuales la única que nos interesa  
es la de tienda, ya que las otras corresponden con ejercicios de sesiones de laboratorio. 

Dentro de esta carpeta nos encontramos los siguientes archivos:

* **home.html**: *Página estática de nuestra pantalla de inicio en la tienda*  
* **product-detail.html**: *Página que muestra el contenido de un producto, cuyos datos carga de forma dinámica*
* **added-success.html**: *Página que se muestra cuando añadimos un producto al carrito*
* **cart.html**: *Página que se muestra cuando accedemos al carrito*
* **login.html**: *Página con el formulario para hacer login*
* **login-fail.html**: *Página que se muestra cuando el login es incorrecto*
* **login-success.html**: *Página que se muestra cuando el login es correcto*
* **not-logged.html**: *Página que se muestra cuando un usuario no logueado quiere añadir productos al carrito*
* **shop-finish.html**: *Página que se muestra cuando procesamos la compra*
* **tienda.json**: *Base de datos de nuestra tienda, con los usuarios, productos y pedidos*
* **client.js**: *Cliente que usamos para hacer nuestras peticiones AJAX*
* **styles**: *Carpeta donde guardamos todos los ficheros de estilos de las diferentes páginas*
* **product_images**: *Carpeta donde guardamos todas las imágenes de la práctica*

Vamos a dividir la explicación de la parte técnica entre base de datos, front y back:

## Base de datos

Para la base de datos haremos uso de un fichero llamado **tienda.json** donde guardaremos la siguiente información:

|         | Usuarios | Productos| Pedidos |
|---------|-------|------|------|
|  Contenido |   Nombre, contraseña, nombre real y email   |   Nombre, precio, descripción, foto, foto alternativa, link y stock  |   Usuario, dirección, númro de tarjeta y productos con nombre y cantidad | 

Este sería el fichero inicial de nuestra base de datos:
```json
{
    "users": [{
            "name": "nachocru",
            "password": "nachocru",
            "real_name": "Nacho",
            "email": "nachocruz@gmail.com"
        },
        {
            "name": "root",
            "password": "root",
            "real_name": "Root",
            "email": "root@gmail.com"
        }
    ],
    "products": [{
            "name": "Zombicide",
            "price": 89.99,
            "description": "Un juego de zombies",
            "photo": "product_images/zombicide.png",
            "alternative_photo": "product_images/zombicide-back.png",
            "link": "zombicide-detail.html",
            "stock": 3
        },
        {
            "name": "Catan",
            "price": 36.99,
            "description": "Un juego de agricultura",
            "photo": "product_images/catan.jpg",
            "alternative_photo": "product_images/catan-back.jpeg",
            "link": "catan-detail.html",
            "stock": 4
        },
        {
            "name": "Virus",
            "price": 14.99,
            "description": "Un juego de pandemias",
            "photo": "product_images/virus.jpg",
            "alternative_photo": "product_images/virus-back.png",
            "link": "virus-detail.html",
            "stock": 10
        },
        {
            "name": "Risk Star Wars",
            "price": 29.99,
            "description": "Un juego de conquista espacial",
            "photo": "product_images/risk.jpg",
            "alternative_photo": "product_images/risk-back.jpg",
            "link": "risk-detail.html",
            "stock": 4
        },
        {
            "name": "Exploding Kittens",
            "price": 19.99,
            "description": "Un juego de gatitos",
            "photo": "product_images/exploding.jpg",
            "alternative_photo": "product_images/explodding-back.png",
            "link": "exploding-detail.html",
            "stock": 7
        },
        {
            "name": "Harry Potter juego de mesa",
            "price": 39.99,
            "description": "Un juego de magia",
            "photo": "product_images/harry.jpg",
            "alternative_photo": "product_images/harry-back.png",
            "link": "harry-details.html",
            "stock": 6
        }
    ],
    "orders": [{
        "user": "nachocru",
        "direction": "Madrid",
        "card": "123456789",
        "products": [{ "name": "Zombicide", "quantity": 1 }]
    }]
}
```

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

La otra implementación destacada desde la parte de front se sitúa dentro de las páginas de detalle de los productos (que son todas iguales con los datos relativos a cada producto). En concreto hemos implementado un carrusel con las imágenes del producto, en el que se puede pinchar para ver distintas imágenes del producto elegido. El código html es el siguiente:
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

La parte de back o servidor se compone únicamente de un fichero, el **tienda.js**.
Primero cargamos las dependencias:
```javascript
const http = require('http');
const fs = require('fs');
const PORT = 9000 // Puerto donde escuchamos 
```
Y a continuación creamos un servidor que atenderá las llamadas que se le hagan:

```javascript
const server = http.createServer((req, res) => {

    console.log("Petición recibida!");
    const myURL = new URL(req.url, 'http://' + req.headers['host']);
    console.log("URL solicitada: " + myURL.pathname);

    let page = '' //-- Página que queremos cargar
    if (myURL.pathname == "/") { //-- Cuando lanzamos nuestra página web
        page = './home.html'
    } else if (myURL.pathname == "/ls") { // Listado con todos los ficheros de la practica
        page = './ls.html'
    } else { // -- En cualquier otro caso
        page = '.' + myURL.pathname;
    }

    console.log("Página solicitada: " + page)

    content = page.split(".").pop()
    console.log("Contenido de la página: " + content);

    fs.readFile(page, (err, data) => {
        let code = 200;
        let code_msg = "OK";
        let content_type = "text/html";

        if (err) { // Mostramos la página de error
            console.log('ha habido error')
            var HOME_HTML = fs.readFileSync('./error.html', 'utf-8');
            res.statusCode = 404;
            res.statusMessage = "Ha habido un error";
            res.setHeader('Content-Type', "text/html");
            res.write(HOME_HTML);
            return res.end();
        }
        switch (content) {
            case 'html':
                content_type = "text/html";
            case 'css':
                content_type = "text/css";
            default:
                content_type = content;
        }
        res.statusCode = code;
        res.statusMessage = code_msg;
        res.setHeader('Content-Type', content_type);
        res.write(data);
        res.end();
    });

});
```
Lo que hacemos cuando recibimos una petición es cargar la url solicitada y en una primera instancia  
verificamos si se trata de la página principal, el listado o cualquier otro contenido solicitado.
Ahora distinguiremos diferentes situaciones en función del contenido que se haya solicitado. Por 
defecto ofreceremos un contenido tipo *text/html* con un code *200*, aunque este código cambiará en caso de no  
encontrar la página solicitada por el usuario, al escribir una url incorrecta por ejemplo, momento en el cual  
se mostrará una página de error. Por último debemos controlar si el contenido a mostrar es tipo html, css, imagen, etc.
Esto se consigue con el método split que recorta el string por un caacter en concreto, en nuestro caso el '.' 
y nos quedamos con la última parte haciendo un *.pop()* que será la que nos indique el tipo de contenido deseado.

Ya solo queda lanzar el servidor:  
```javascript
server.listen(PORT);
```
# Manual de usuario
Hola comprador con buen gusto! A continuación le vamos a explicar las claves para poder acceder a la tienda con lo último en juegos de mesa. Solo tendrá que seguir los siguientes pasos:
1. Descarga el repositorio correspondiente a la carpeta de tienda.
2. Una vez descargada, abra un terminal en dicha carpeta o bien abriendo el proyecto desde el **Visual Studio Code**
3. Ejecute el siguiente comando: *node tienda.js*. Esto lanzará el servidor de la tienda que ya estará lista para su navegación.
4. Abra un navegador y escriba *localhost:9000* o bien *127.0.0.1:9000*.
5. Ya está dentro de la tienda!! Ahora siéntase libre de navegar y ver los productos tan interesantes que tenemos. Procedemos a explicarle el funcionamiento de las siferentes pantalllas:
  - **Pantalla princial:** En esta pantalla verá todos los productos disponibles en la tienda. Si pasa el ratón sobre la tarjeta de cualquier producto verá cómo esta se gira, mostrando otra imagen del juego en cuestión y un enlace para saber más acerca del producto.
  - **Pantalla de producto:** Pincando en los enlaces de los productos accederá a la página del producto en cuesión. Aquí encontrará en primer lugar un carrusel de fotos que puede pasar pinchando en las flechas o bien en los puntitos inferiores. A continuación verá una ficha técnica con información sobre el producto seleccionado y por último un botón que le permite regresar a la pantalla inicial.
  - **Pantalla de listado:** Si usted escribe en la url *localhost:9000/ls* se le mostrará una pantalla con el listado de todos los ficheros disponibles en esta práctica, ya sean ficheros html, css o imágenes propiamente dichas. Pulsando sobre cualquiera de ellos le llevará al contenido solicitado.
  - **Pantalla de error:** Si decides escribir una url que no exista dentro del proyecto (que no sea ninguna de las mostradas en el apartado del listado) se te redit¡rigirá a esta pantalla de error personalizada.

# Mejoras
Como mejoras para esta práctica se han añadido las siguientes:
- Listado con todos los ficheros disponibles en la 