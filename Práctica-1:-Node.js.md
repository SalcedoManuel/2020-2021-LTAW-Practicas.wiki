![](https://github.com/SalcedoManuel/2020-2021-LTAW-Practicas/blob/main/P1_Portada.JPG)

# Índice

# Documentación Técnica sobre la práctica.

* Esta es la primera de las cuatro prácticas de la asignatura de Laboratorio de Sistemas Audiovisuales y Multimedia.
Esta práctica se divide en dos partes, la parte perteneciente al servidor y otra al navegador.
El programa que hará de servidor y el Back-end será "tienda.js" y la parte de front-end index.html

* Servidor

   * Para comenzar y crear el servidor lo primero será el crear las constantes que se van a usar.
     La última por ejemplo, comunica el puerto que será el número **9000**.
```javascript
//-- Creación de las constantes
const http = require('http');
const url = require('url');
const fs = require('fs');
const PUERTO = 9000;
```
   * Después de la creación de las constantes comenzamos con la creación del servidor como tal. Cada vez que nuestro js reciba una petición para un elemento nuestro programa obtendrá los parámetros claves como el tipo de archivo y el nombre del archivo. En el primer script se obtendrá el tipo y en el segundo el nombre del archivo.

```javascript
//-- Comenzamos con el servidor
http.createServer((req, res) => {
  //-- Hemos recibido una petición
  console.log("---> Peticion recogida");
  let q = url.parse(req.url, true);  
  var tipo = q.pathname.split(".")[1];
  console.log("Recurso:" + q.pathname);
```
```javascript
  //-- Obtener fichero a devolver
  switch (q.pathname) {    
    //-- Pagina principal
    case "/":
      filename = "index.html";
      break;
    //-- Pagina de acceso
    default:
    //-- Se obtiene el nombre del fichero deseado.
    filename = q.pathname.substr(1);
  }
```
   * Luego de la obtención de los parámetros anteriores se pasa a la obtención del mime o 'content-type' para así poder mostar por el navegador lo pedido. Para ello se hace lo mostrado en el siguiente script.
```javascript
let mime = "";
   
    switch (tipo) {
      case "js":
        mime = "application/js"
      case "json":
        mime = "application/json";
        break;
      case "jpg":
        mime = "image/jpg";
        break;
      case "png":
        mime = "image/png";
        break;
      case "ico":
        mime = "image/ico";
        break;
      case "html":
        mime = "text/html";
        break;
      case "css":
        mime = "text/css";
        break;
      case "svg":
        mime = "image/svg+xml";
        break;
      default:
        mime = "text/html";
    }
  }
```
   * Después de la obtención del mime o del Content-type se puede gestionar la petición. Para ello se ha realizado lo recogido en el script.


```javascript
    fs.readFile(filename, function(err, data) {

      if (err) {
        res.writeHead(404, {'Content-Type': 'na'});
        return res.end("404 Not Found");
      }

    res.writeHead(200, {'Content-Type': mime});
    res.write(data);
    res.end();
  });
```

   * Al acabar el último script el programa seguirá escuchando por si recibe más peticiones.
 
# Funcionamiento y Visualización Gráfica.

* ¿Cómo funciona?

![](https://github.com/SalcedoManuel/2020-2021-LTAW-Practicas/blob/main/P1/wiki/interfaz.JPG)

El funcionamiento es muy simple, pulsando en los cuatro botones dinámicos (mejora) y en las imágenes que aparecen se puede llegar a los productos pedidos.


A continuación, se mostrará un cliente el cuál podrá tanto volver a la página inicial como a otros productos.

![](https://github.com/SalcedoManuel/2020-2021-LTAW-Practicas/blob/main/P1/wiki/cubo2.JPG)

# Mejoras

* Se añadió un producto mas.

* Se añadió un icono en el encabezado.

![](https://github.com/SalcedoManuel/2020-2021-LTAW-Practicas/blob/main/P1/wiki/icono.JPG)



# Código

**Código de tienda.js**
```javascript
//-- Creación de las constantes
const http = require('http');
const url = require('url');
const fs = require('fs');
const PUERTO = 9000;


http.createServer((req, res) => {
  console.log("---> Peticion recogida")
  let q = url.parse(req.url, true);  
  var tipo = q.pathname.split(".")[1];
  console.log("Recurso:" + q.pathname);
  
  let filename = "";

  //-- Obtener fichero a devolver
  switch (q.pathname) {
    
    //-- Pagina principal
    case "/":
      filename = "index.html";
      break;
    //-- Pagina de acceso
    default:
    filename = q.pathname.substr(1);
  }
    let mime = "";
   
    switch (tipo) {
      case "js":
        mime = "application/js"
      case "json":
        mime = "application/json";
        break;
      case "jpg":
        mime = "image/jpg";
        break;
      case "png":
        mime = "image/png";
        break;
      case "ico":
        mime = "image/ico";
        break;
      case "html":
        mime = "text/html";
        break;
      case "css":
        mime = "text/css";
        break;
      case "svg":
        mime = "image/svg+xml";
        break;
      default:
        mime = "text/html";
    }

    fs.readFile(filename, function(err, data) {

      if (err) {
        res.writeHead(404, {'Content-Type': 'na'});
        return res.end("404 Not Found");
      }

    res.writeHead(200, {'Content-Type': mime});
    res.write(data);
    res.end();
  });
}).listen(PUERTO);

console.log("Servidor corriendo...")
console.log("Puerto: " + PUERTO)
´´´

**Código de index.html (La página principal de la tienda)**

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <link rel="stylesheet" href="styles.css">
    <link rel="shortcut icon" href="favicon.png">
    <title>Cuboingenio. Los mejores cubos del mercado. </title>
  </head>
  <body>
    <div class="Cabecera">
      <h3>¿Necesitas Ayuda?</h3> 
    </div>
    <div class="Portada">
      <img id="Logos" src="logo.svg" style="text-align: center" alt="logo_cubingenio">
    </div>
    
    <div class="Botones">
      <button class="button"> <a href="cubo2x2.html"><span id="b1">Cubos 2x2</span></a></button>
      <button class="button"> <a href="cubo3x3.html"><span id="b1">Cubos 3x3</span></a></button>
      <button class="button"> <a href="cubo4x4.html"><span id="b1">Cubos 4x4</span></a></button>
      <button class="button"> <a href="cuboespecial.html"><span id="b1">Otros Cubos</span></a></button>
    </div>
    <div class="Producto">
      <table>
        <tr>
          <div>
            <th><a href="cubo2x2.html"><img src="cubo_2x2.png" style="width: 300px;" alt="Producto Ofertado"></a></th>
            <th style="width:50%">
              <div class="Oferta" style="background: cornsilk;">
                <h1 style="text-align: left; color: black;">Cubo 2x2</h1>
                <h3 style="text-align: left;">Cubo de 2 piezas por 2 piezas en cada cara con diseño curvilíneo
                  con el fin de adaptarse mejor a la mano del usuario que lo utiliza.</h3>
                <h3 style="text-align: left;">Precio:</h3>
                <h1 style="color: black;"><s style="color: red;"><b style="color: black;">15€</b></s>  10€</h1>
              </div>
          </div>            
        </tr>
        <tr>
          <div>
            <th><a href="cubo4x4.html"><img src="cubo_4x4.png" style="width: 300px;" alt="Segundo producto ofertado"></a></th>
            <th style="width:10%">
              <div class="Oferta" style="background: cornsilk;">
                <h1 style="text-align: left; color: black;">Cubo 4x4</h1>
                <h3 style="text-align: left;">Cubo de 4 colores por 4 colores en cada cara con diseño curvilíneo
                   con el fin de adaptarse mejor a la mano del usuario que lo utiliza.</h3>
                <h3 style="text-align: left;">Precio</h3>
                <h1 style="color: black;"><s style="color: red;"><b style="color: black;">19€</b></s>  14€</h1>
            </div>
          </div>
        </tr>
        <tr>
          <div>
            <th><a href="cuboespecial.html"><img src="cubo_especial.png" style="width: 300px;" alt="Cubo Especial"></a></th>
            <th style="width:10%">
              <div class="Oferta" style="background: cornsilk;">
                <h1 style="text-align: left; color: black;">Cubo Megamix</h1>
                <h3 style="text-align: left;">Cubo de 12 caras. Es de los cubos más sencillos de hacer si quieres empezar con los cubos más extravagantes.</h3>
                <h3 style="text-align: left;">Precio:</h3>
                <h1 style="color: black;"><s style="color: red;"><b style="color: black;">25€</b></s>  16€</h1>
              </div>
          </div> 
        </tr>
      </table>
    </div>
  </body>
</html>
´´´

** Tienda de un producto Cubo 2x2 **
```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <link rel="stylesheet" href="styles.css">
    <link rel="shortcut icon" href="favicon.png">
    <title>Cuboingenio. Los mejores cubos del mercado. </title>
  </head>
  <body>
    <div class="Cabecera">
      <h3>¿Necesitas Ayuda?</h3> 
    </div>
    <div class="Portada">
      <img id="Logos" src="logo.svg" style="text-align: center" alt="logo_cubingenio">
    </div>
    
    <div class="Botones">
      <button class="button"> <a href="cubo2x2.html"><span id="b1">Cubos 2x2</span></a></button>
      <button class="button"> <a href="cubo3x3.html"><span id="b1">Cubos 3x3</span></a></button>
      <button class="button"> <a href="cubo4x4.html"><span id="b1">Cubos 4x4</span></a></button>
      <button class="button"> <a href="cuboespecial.html"><span id="b1">Otros Cubos</span></a></button>
    </div>
    <div class="Producto">
      <table>
        <tr>
          <div>
            <th><a href="cubo2x2.html"><img src="cubo_2x2.png" style="width: 300px;" alt="Producto Ofertado"></a></th>
            <th style="width:50%">
              <div class="Oferta" style="background: cornsilk;">
                <h1 style="text-align: left; color: black;">Cubo 2x2</h1>
                <h3 style="text-align: left;">Cubo de 2 piezas por 2 piezas en cada cara con diseño curvilíneo
                  con el fin de adaptarse mejor a la mano del usuario que lo utiliza.</h3>
                <h3 style="text-align: left;">Precio:</h3>
                <h1 style="color: black;"><s style="color: red;"><b style="color: black;">15€</b></s>  10€</h1>
              </div>
          </div>            
        </tr>
        <tr>
          <div>
            <th><a href="cubo4x4.html"><img src="cubo_4x4.png" style="width: 300px;" alt="Segundo producto ofertado"></a></th>
            <th style="width:10%">
              <div class="Oferta" style="background: cornsilk;">
                <h1 style="text-align: left; color: black;">Cubo 4x4</h1>
                <h3 style="text-align: left;">Cubo de 4 colores por 4 colores en cada cara con diseño curvilíneo
                   con el fin de adaptarse mejor a la mano del usuario que lo utiliza.</h3>
                <h3 style="text-align: left;">Precio</h3>
                <h1 style="color: black;"><s style="color: red;"><b style="color: black;">19€</b></s>  14€</h1>
            </div>
          </div>
        </tr>
        <tr>
          <div>
            <th><a href="cuboespecial.html"><img src="cubo_especial.png" style="width: 300px;" alt="Cubo Especial"></a></th>
            <th style="width:10%">
              <div class="Oferta" style="background: cornsilk;">
                <h1 style="text-align: left; color: black;">Cubo Megamix</h1>
                <h3 style="text-align: left;">Cubo de 12 caras. Es de los cubos más sencillos de hacer si quieres empezar con los cubos más extravagantes.</h3>
                <h3 style="text-align: left;">Precio:</h3>
                <h1 style="color: black;"><s style="color: red;"><b style="color: black;">25€</b></s>  16€</h1>
              </div>
          </div> 
        </tr>
      </table>
    </div>
  </body>
</html>

´´´
