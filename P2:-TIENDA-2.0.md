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

## Front

La parte de front consiste básicamente en páginas html. La gran diferencia que hemos implementado respecto a la práctica anterior es el uso de informació dinámica, que el servidor nos sirve directamente desde la base de datos. De esta forma, si en el futuro queremos cambiar el nombre de algún producto, su foto o lo que sea, bastará con cambiarlo en el fichero de base de datos y ya se actualizará en todas las pantallas de la web. Esto se consigue poniendo identificadores como los siguientes y con el método replae por parte del servidor, que veremos más adelante en la parte del back:
```html
            <div class="viewport">
                <div class="flip-card">
                    <div class="card-front">
                        <p>PRODUCT3<br> PRICE3 €
                        </p>
                        <img class="product_img" src="PHOTO3">
                    </div>
                    <div class="card-back">
                        <a class="card-link" href="LINK3">Saber más...</a>
                        <img class="product_img" src="ALTERNATIVE_PHOTO3">
                    </div>
                </div>
            </div>
```
Tmabién desde a parte del front vamos a destacar el uso de las peticione **AJAX** para la búsqueda de autocompletado en el buscador de productos, los cuales se muestran en el caso de que **contengan** los caracteres escritos en la caja de búsqueda.
Para hacer uso de este cliente debemos incluir en el fichero html el script ```<script src="client.js" defer></script>``` y hacer uso del programa cliente:
```javascript

//-- Elementos HTML para mostrar informacion
const display1 = document.getElementById("display1");

//-- Caja de busqueda
const caja = document.getElementById("caja");

//-- Retrollamda del boton de Ver productos
caja.oninput = () => {

    //-- Crear objeto para hacer peticiones AJAX
    const m = new XMLHttpRequest();

    //-- Función de callback que se invoca cuando
    //-- hay cambios de estado en la petición
    m.onreadystatechange = () => {

        //-- Petición enviada y recibida. Todo OK!
        if (m.readyState == 4) {

            //-- Solo la procesamos si la respuesta es correcta
            if (m.status == 200) {

                //-- La respuesta es un objeto JSON
                let productos = JSON.parse(m.responseText)

                console.log("PRODUCTOOOS: " + productos);

                //-- Borrar el resultado anterior
                display1.innerHTML = "";

                //--Recorrer los productos del objeto JSON
                for (let i = 0; i < productos.length; i++) {
                    let link;
                    switch (productos[i]) {
                        case 'Risk Star Wars':
                            link = 'risk-detail.html';
                            break;
                        case 'Exploding Kittens':
                            link = 'exploding-detail.html';
                            break;
                        case 'Harry Potter juego de mesa':
                            link = 'harry-details.html';
                            break;
                        default:
                            link = productos[i].toLowerCase() + '-detail.html'
                            break;
                    }

                    //-- Añadir cada producto al párrafo de visualización
                    display1.innerHTML += '<div class="search"><a href="' + link + '">' + productos[i] + '</a></div>';
                    //display1.innerHTML += '<a class="search" href="' + productos[i].toLowerCase(); + '-detail.html">' + productos[i] + '</a>';
                }

            } else {
                //-- Hay un error en la petición
                //-- Lo notificamos en la consola y en la propia web
                console.log("Error en la petición: " + m.status + " " + m.statusText);
                display1.innerHTML += '<p>ERROR</p>'
            }
        }
    }

    console.log(caja.value.length);

    //-- La peticion se realia solo si hay al menos 1 carácter
    if (caja.value.length >= 1) {

        //-- Configurar la petición
        m.open("GET", "/productos?param1=" + caja.value, true);

        //-- Enviar la petición!
        m.send();

    } else {
        display1.innerHTML = "";
    }
}
```
El resumen de este cliente es que recibe en tiempo real lo que se escriba en la caja de búsqueda y si el nombre de algún producto coincide con lo escrito, se añadirá debajo de la caja de búsqueda un pequeño div con el nombre del producto coincidente y su enlace a la página del detalle.

Otro hecho importante implementado en esta práctica es el uso de formularios en varias partes de la aplicación. Aquí mostramos el ejemplo de uno de ellos:
```html
    <form action="/procesar" method="get" class="form">
        Nombre de usuario:
        <input type="text" name="name" />
        <p></p>
        Contraseña:
        <input type="text" name="password" />
        <p></p>
        <input type="submit" value="Iniciar Sesión" />
    </form>
```
Usamos el método get y la url de procesamiento será */procesar*, a la cual se envían 2 parámetros que son name y password.

## Back

La parte del back se encuentra en el fichero **tienda.js** y es bastante extenso y complejo de explicar.
Vamos a hacer un resumen con las funcionalidades más importantes implementadas.
- **Control para servir las diferentes páginas:** El servidor recibirá por parte del usuario las diferentes páginas cargadas y las tratará de una forma u otra para ofrecer su contenido al usuario. Este es un ejemplo de como se ejecuta un código u otro en función de la página solicitada:
```javascript
...
else if (page == './zombicide-detail.html') {
        let content = setProductData("Zombicide");
        let content_type = "text/html";
        //-- Enviar la respuesta
        res.setHeader('Set-Cookie', "product=" + "Zombicide");
        sendContent(res, content, content_type);
    } else if (page == './catan-detail.html') {
        let content = setProductData("Catan");
        let content_type = "text/html";
        //-- Enviar la respuesta
        res.setHeader('Set-Cookie', "product=" + "Catan");
        sendContent(res, content, content_type);
    } else if (page == './virus-detail.html') {
        let content = setProductData("Virus");
        let content_type = "text/html";
        //-- Enviar la respuesta
        res.setHeader('Set-Cookie', "product=" + "Virus");
        sendContent(res, content, content_type);
...
``` 
- **Otención de parámetros de la base de datos:** Antes de lanzar nuestro servidor cargamos en distintos arrays los parámetros ue vamos a tratar en la aplicación, por ejemplo tendremos un array con los nombres de los productos, otro con los precios, otro con los usuarios, etc...
```javascript
var product_names = []; // Obtener del fichero json los nombres de los productos
tienda["products"].forEach((element, index) => {
    product_names.push(element["name"])
});

var product_prices = []; // Obtener del fichero json los precios de los productos
tienda["products"].forEach((element, index) => {
    product_prices.push(element["price"])
});
```
- **Tratamiento de cookies:** Para identificar si un usario está o no logeado, para saber en qué producto estamos actualmente o para saber los productos añadidos al carrito haremos uso de cookies. Por un lado escribiremos las cookies con ```res.setHeader('Set-Cookie', "user=" + name);``` en el apartado deseado, y por otro lado definiremos tres funciones para obtener las cookies actuales cada vez que se entre a una nueva página. Este es el ejemplo de la función que obtiene la cookie del usuario:
```javascript
function get_user(req) {
    //-- Leer la Cookie recibida
    const cookie = req.headers.cookie;

    //-- Hay cookie
    if (cookie) {
        //-- Obtener un array con todos los pares nombre-valor
        let pares = cookie.split(";");
        //-- Variable para guardar el usuario
        let user;
        //-- Recorrer todos los pares nombre-valor
        pares.forEach((element, index) => {
            //-- Obtener los nombres y valores por separado
            let [nombre, valor] = element.split('=');
            //-- Leer el usuario
            //-- Solo si el nombre es 'user'
            if (nombre.trim() === 'user') {
                user = valor;
            }
        });
        //-- Si la variable user no está asignada
        //-- se devuelve null
        return user || null;
    }
}
```
- **Servir información de manera dinámica:** Ahora tendremos una única página de producto a la que se le cargará la información necesaria cuando accedemos a un producto en concreto:
```javascript
function setProductData(name) {
    var PRODUCT_DETAIL_HTML = fs.readFileSync('product-detail.html', 'utf-8');
    let content;
    let indice = product_names.indexOf(name);


    // Reemplazamos todos los datos
    content = PRODUCT_DETAIL_HTML.replace("PRODUCT_NAME", name);
    content = content.replace("PRODUCT_TITLE", name);
    content = content.replace("PRICE", product_prices[indice]);
    content = content.replace("STOCK", product_stocks[indice]);
    content = content.replace("PHOTO", product_photo[indice]);
    content = content.replace("ALTERNATIVE_PHOTO", product_alternative_photo[indice]);
    content = content.replace("DESCRIPTION", product_descriptions[indice]);
    if (product_stocks[indice] != 0) {
        content = content.replace("BUTTON", `<button class="buy_button"><a style="text-decoration:none; color:rgb(53, 53, 53)" href="/anadir">Añadir al carrito</a></button>`);
    } else {
        content = content.replace("BUTTON", 'No hay stock de este producto');
    }

    return content;
}
```
Además distinguimos si tiene stock para añadirlo al carrito o si no quedan unidades.
 - **Modificación del fichero de la base de datos:** Cuando se tramita un pedido o disminuyamos el stock de algún producto podremos modificar el contenido del fichero de la base de datos mediante el siguiente fragmento de código:
```javascript
if (carrito) {
            product_carrito.forEach((element, index) => {
                if (element.quantity != 0) {
                    tienda["orders"].push({
                        "user": user,
                        "direction": direction,
                        "card": card,
                        "products": [{
                            "name": element.name,
                            "quantity": element.quantity
                        }]
                    })
                }
            })
        }
        //-- Añadimos esta info al fichero json
        //-- Modificar el nombre del producto 2


        //-- Convertir la variable a cadena JSON
        let myJSON = JSON.stringify(tienda);

        //-- Guardarla en el fichero destino
        fs.writeFileSync(FICHERO_JSON, myJSON);
```
# Manual de usuario
Saludos telecomprador. ¿Estás preparado para completar tu pedido en los mejores juegos de mesa? Pues sólo tendrás que seguir los siguientes pasos:
1. Descarga el repositorio correspondiente a la carpeta de tienda.
2. Una vez descargada, abra un terminal en dicha carpeta o bien abriendo el proyecto desde el **Visual Studio Code**
3. Ejecute el siguiente comando: *node tienda.js*. Esto lanzará el servidor de la tienda que ya estará lista para su navegación.
4. Abra un navegador y escriba *localhost:9000* o bien *127.0.0.1:9000*.
5. Ya está dentro de la tienda!! Ahora siéntase libre de navegar y ver los productos tan interesantes que tenemos. Procedemos a explicarle el funcionamiento de las siferentes pantallas:
  - **Pantalla princial:** En esta pantalla verá todos los productos disponibles en la tienda. Si pasa el ratón sobre la tarjeta de cualquier producto verá cómo esta se gira, mostrando otra imagen del juego en cuestión y un enlace para saber más acerca del producto. Además tendremos un buscador donde se puede escribir y si lo escrito coincide con el nombre de algún producto se desplegará un menú donde se puede pinchar para acceder a los detalles de ese producto. La primera vez que entremos no estaremos logueados por lo que se nos habilitará un enlace para iniciar sesión. También tenemos un enlace al carrito para ver lo que hemos añadido hasta ahora (siempre que estemos logeados).
  - **Pantalla de login:** En esta pantalla tendremos la oportunidad de loguearnos con nuestro nombre de usuario y contraseña. Si coincide con algún usuario de la base de datos se nos llevará a la pantalla de login exitoso. En caso contrario nos dirigirá a la pantalla de login fallido.
  - **Pantalla de producto:** Pinchando en los enlaces de los productos accederá a la página del producto en cuesión. Aquí encontrará en primer lugar un carrusel de fotos que puede pasar pinchando en las flechas o bien en los puntitos inferiores. A continuación verá una ficha técnica con información sobre el producto seleccionado y el stock disponible. Si queda stock se nos dará la posibilidad de añadir el producto al carrito siemrpe y cuando estemos logueados, momento en el que nos dirigirá a la patalla de *producto añadido al carito*. Por último tenemos un botón que le permite regresar a la pantalla inicial.
  - **Pantalla de carrito:** Si pinchamos en el carrito o bien se accede a tramitar el pedido cuando hemos añadido algún producto al carrito se nos desplegará la pantalla del carrito. En esta pantalla vermos un resumen del pedido y se nos pedirá introducir nuestra dirección de envío y número de tarjeta de crédito. Si finalizamos la compra se reseteará el carrito, y podremos volver a hacer algún pedido. 

# Mejoras
Como mejoras para esta práctica se han añadido las siguientes:
- Verificación de usuario y contraseña al hacer loggin
- Contenido de las páginas ofrecido de forma dinámica
- Control de stock de los productos
- Posibilidad de terminar un pedido y realizar otro reseteando la cookie del carrito
