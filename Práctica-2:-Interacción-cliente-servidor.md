![](https://github.com/SalcedoManuel/2020-2021-LTAW-Practicas/blob/main/P2_Portada.JPG)

# Índice

* [Documentación Técnica y Funcionamiento](https://github.com/SalcedoManuel/2020-2021-LTAW-Practicas/wiki/Pr%C3%A1ctica-2:-Interacci%C3%B3n-cliente-servidor#documentaci%C3%B3n-t%C3%A9cnica-y-funcionamiento)

* [JSON](https://github.com/SalcedoManuel/2020-2021-LTAW-Practicas/wiki/Pr%C3%A1ctica-2:-Interacci%C3%B3n-cliente-servidor#json)

* [Mejoras](https://github.com/SalcedoManuel/2020-2021-LTAW-Practicas/wiki/Pr%C3%A1ctica-2:-Interacci%C3%B3n-cliente-servidor#mejoras)

* [Código](https://github.com/SalcedoManuel/2020-2021-LTAW-Practicas/wiki/Pr%C3%A1ctica-2:-Interacci%C3%B3n-cliente-servidor#mejoras)

# Documentación Técnica y Funcionamiento

Para arrancar el programa solo se necesita aplicar: **node tienda.js** en el sitio donde esté el archivo. En el navegador solo es necesario escribir http://127.0.0.1:9000 para poder acceder a la página web.

El repositorio en esta práctica está mas organizado, empezando por separar los ejercicios de la práctica final.

![](https://github.com/SalcedoManuel/2020-2021-LTAW-Practicas/blob/main/P2/wiki/repositorio.JPG)

En la parte de afuera, es decir, en la carpeta de P2 se distinguen varias carpetas de entre ellas solo nos quedaremos con "tienda_interfaz" puesto que es la carpeta donde se guarda el css y los html necesarios para la realización de la práctica.

* Además de las carpetas están tres archivos importantes: el tienda.json, el tienda.js y cliente.js

   * **tienda.json**: Se almacena toda la información de la tienda como pedidos, clientes y productos.
   * **tienda.js**: El servidor de la tienda.
   * **cliente.js**: Usado para las búsquedas.

* **COOKIES**:

En esta práctica se han utilizado las cookies para almacenar los productos de la tienda y además el nombre de usuario al registrarse.
Cualidades que permiten que aparezca el nombre del usuario durante la ejecución del mismo.

![](https://github.com/SalcedoManuel/2020-2021-LTAW-Practicas/blob/main/P2/wiki/cookies.JPG)

* **BÚSQUEDAS** 

El programa cumple el perfectamente su cometido, mostrar los productos mientras se están escribiendo en el display de búsqueda. Además al darle a buscar 
el programa te envía a la página del producto con mayor similitud.



* **REGISTRO**

El programa posee una función de registro la cual se utiliza para poder realizar los pedidos. **NO se puede realizar el pedido si no estas registrado** saliendo un mensaje informando que es necesario realizar el ingreso en la web para poder pedir. Además, como **mejora** implementada se necesita la contraseña del usuario para poder acceder. En el apartado JSON se muestra los usuarios disponibles.

![](https://github.com/SalcedoManuel/2020-2021-LTAW-Practicas/blob/main/P2/wiki/login.JPG)

* **Tramitar Pedido y Control de Stock**

El usuario con la sesión iniciada que desee tramitar su pedido podrá hacerlo escribiendo su dirección y su tarjeta de crédito. El pedido se tramitará siempre y cuando se tengan suficientes cubos para poder vender. Si no se tiene suficiente stock se cancelará el pedido al completo.



* **Visualización Gráfica**

Para poder acceder a las páginas privadas de cada producto hay que pinchar en las **imágenes de los cubos**.
![](https://github.com/SalcedoManuel/2020-2021-LTAW-Practicas/blob/main/P2/wiki/pagina_principal.JPG)


# JSON

Para poder iniciar sesión mismamente se necesita conocer en profundidad el tienda.json pero en este apartado se hará un resumen
* Hay tres partes principales: "Productos", "Usuarios" y "Pedidos".

   * Productos en esta práctica tenemos tres: **Cubo 3x3, Cubo 4x4 y Cubo 2x2**
   
   * Usuarios tenemos 3:

    > Primer usuario: Nombre **root** y Contraseña **root**.

    > Segundo Usuario: Nombre: **Manuel** y Contraseña **LTAW**.

    > Tercer Usuario: Nombre: **Chuck** y Contraseña **ObiNorris**

```json
[{"products":[{"name":"Cubo 3x3","descriptor":"Cubo de Rubik 3x3","stock":5,"price":"12 €"},{"name":"Cubo 4x4","descriptor":"Cubo de Rubik 4x4","stock":6,"price":"15 €"},{"name":"Cubo 2x2","descriptor":"Cubo de 2x2","stock":10,"price":"18 €"}]},{"users":[{"username":"root","name":"Admin","password":"root","email":"Admin@root.com"},{"username":"Manuel","name":"Manuel Salcedo","password":"LTAW","email":"m.salcedoa.2016@alumnos.urjc.es"},{"username":"Chuck","name":"Chuck Norris","password":"ObiNorris","email":"nuncapierdo@norris.es"}]},{"pedidos":{}}]
```

# Mejoras

* Se ha implementado el uso de contraseñas para acceder al servidor.

* Se realiza un control del stock asegurándose de que no se vende más stock del que se dispone. También se avisa al usuario cual es el producto agotado para que cuando vuelva a hacer la compra no escoja más productos de los disponibles.


# Código