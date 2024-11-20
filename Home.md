**URBAN** es la aplicación que conecta a vendedores y compradores en un entorno moderno y dinámico. Pensada para apoyar a las pymes urbanas, ofrece una plataforma donde pueden exhibir y comercializar sus productos fácilmente. Los usuarios disfrutan de una experiencia intuitiva, con acceso rápido a una amplia variedad de productos y herramientas que facilitan el proceso de compra y venta. Con URBAN, potenciamos el comercio local y transformamos la manera de vender en la ciudad.

![Cargando](https://github.com/SiriusLS/Trabajo3Android/blob/master/Git/Logo.png)

#### **Requerimiento: Menú**

El menú es la pantalla principal de navegación, con una barra inferior que permite acceder al inicio, carrito y lista de deseos. Su diseño es simple e intuitivo, facilitando el acceso rápido a las funciones clave de la aplicación.
Navegación rápida mediante los íconos inferiores.
Diseño accesible y minimalista para facilitar el uso.
#### **Relaciones**:
- Todos los casos están directamente conectados al nodo del menú principal.

**Preview**

![Cargando](https://github.com/SiriusLS/Trabajo3Android/blob/master/Git/PantallaMenu.png)


#### **Requerimiento: Pantalla Producto**
La pantalla de detalle de producto permite al usuario visualizar información específica de un producto seleccionado. Muestra el nombre, la imagen, el precio, la cantidad seleccionable y una descripción detallada del producto. Incluye un botón para añadir el producto al carrito y una opción para marcarlo como favorito, facilitando la interacción del usuario con el producto y mejorando la experiencia de compra.

#### **Relaciones**:
- "Añadir producto al carrito" y "Añadir producto a lista de deseos" **extienden** de "Ver detalles de producto". 
- "Filtrar productos" es opcional y se asocia a "Ver lista de productos". 

**Preview**

![Cargando](https://github.com/SiriusLS/Trabajo3Android/blob/master/Git/PantallaProducto.png)

#### **Requerimiento pantalla de carrito de compras:**
permite al usuario gestionar los productos añadidos para su compra. Muestra una lista de productos con detalles como imagen, nombre, precio y cantidad seleccionada. Además, ofrece la posibilidad de modificar la cantidad de productos o eliminarlos del carrito. Incluye un botón para continuar con el proceso de compra, proporcionando un resumen claro y accesible de los productos seleccionados.

#### **Relaciones**:
- "Modificar cantidades" y "Eliminar producto del carrito" son extensiones de "Ver contenido del carrito". 
- "Proceder al pago" se asocia directamente con "Ver contenido del carrito".


**Preview**


![Cargando](https://github.com/SiriusLS/Trabajo3Android/blob/master/Git/PantallaCarrito.png)

#### **Requerimiento pantalla de lista de deseos: **
permite al usuario guardar productos que le interesan para futuras consultas o compras. Muestra una lista de productos con detalles como nombre, precio e imagen. Los usuarios también pueden agregar notas personalizadas a cada producto. Esta funcionalidad facilita organizar y gestionar productos favoritos o de interés de forma sencilla.

#### **Relaciones**:
- "Mover producto al carrito" es una extensión de "Ver lista de deseos". 
- "Eliminar producto" está conectado directamente con "Ver lista de deseos". 


**Preview**

![Cargando](https://github.com/SiriusLS/Trabajo3Android/blob/master/Git/PantallaListaDeDeseos.png)

Prototipos de Baja Fidelidad
**Preview**

![Cargando](https://github.com/SiriusLS/Trabajo3Android/blob/master/Git/WireFrame.png)

#### **Casos de uso**
![](https://github.com/SiriusLS/Trabajo3Android/blob/master/Git/CasosDeUso.png)





#############  **Requerimientos técnicos**
Cliente Android
Lenguaje: Kotlin
Framework UI: Jetpack Compose
Consumo de API: Retrofit
Gestión de imágenes: Coil
Compatibilidad: Mínimo Android 8.1 (API 27), recomendado Android 13 (API 34)







