![](https://github.com/SalcedoManuel/2020-2021-LTAW-Practicas/blob/main/P1_Portada.JPG)

# Índice

* [Documentación Técnica](#https://github.com/SalcedoManuel/2020-2021-LTAW-Practicas/wiki/Pr%C3%A1ctica-1:-Node.js#documentaci%C3%B3n-t%C3%A9cnica-sobre-la-pr%C3%A1ctica)


* [Funcionamiento](https://github.com/SalcedoManuel/2020-2021-LTAW-Practicas/wiki/Pr%C3%A1ctica-1:-Node.js#funcionamiento-y-visualizaci%C3%B3n-gr%C3%A1fica)

* [Mejoras](https://github.com/SalcedoManuel/2020-2021-LTAW-Practicas/wiki/Pr%C3%A1ctica-1:-Node.js#funcionamiento-y-visualizaci%C3%B3n-gr%C3%A1fica)

* [Código](https://github.com/SalcedoManuel/2020-2021-LTAW-Practicas/wiki/Pr%C3%A1ctica-1:-Node.js#c%C3%B3digo)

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

* ¿Cómo funciona? --> http://127.0.0.1:9000/

![](https://github.com/SalcedoManuel/2020-2021-LTAW-Practicas/blob/main/P1/wiki/interfaz.JPG)

El funcionamiento es muy simple, pulsando en los cuatro botones dinámicos (mejora) y en las imágenes que aparecen se puede llegar a los productos pedidos.


A continuación, se mostrará un cliente el cuál podrá tanto volver a la página inicial como a otros productos.

![](https://github.com/SalcedoManuel/2020-2021-LTAW-Practicas/blob/main/P1/wiki/cubo2.JPG)

# Mejoras

* Se añadió un producto mas.

* Se añadió un icono en el encabezado.

* Botones dinámicos.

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
