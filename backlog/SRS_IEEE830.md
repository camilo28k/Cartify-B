# Especificación de Requisitos de Software (SRS) - Cartify B

## 1.1 Introducción

### 1.1.1 Propósito
Especificar de manera clara, completa y verificable el comportamiento, interfaces, restricciones y criterios de aceptación de la plataforma de comercio electrónico Cartify B, desarrollada bajo una arquitectura de microservicios para la gestión de productos, carritos de compra, pedidos y pagos.

El documento SRS servirá como base para el diseño, implementación, pruebas, despliegue y validación de los diferentes componentes del sistema, garantizando la trazabilidad entre requisitos, historias de usuario, casos de uso y funcionalidades implementadas.

### 1.1.2 Alcance
Cartify B es una plataforma de comercio electrónico que permite a los usuarios registrarse, explorar productos, gestionar un carrito de compras, realizar pedidos y efectuar pagos dentro de un entorno seguro y escalable.

La plataforma incluye:
* Registro e inicio de sesión de usuarios.
* Gestión de roles (Administrador y Cliente).
* Consulta y búsqueda de productos.
* Gestión de catálogo e inventario.
* Gestión de carrito de compras.
* Creación y seguimiento de pedidos.
* Procesamiento y registro de pagos.
* Panel administrativo para la gestión de productos y pedidos.
* Arquitectura basada en microservicios.
* APIs REST para comunicación entre servicios.

No incluye en esta primera versión:
* Integración con proveedores logísticos.
* Programa de fidelización o puntos.
* Sistema de cupones o descuentos avanzados.
* Marketplace de múltiples vendedores.
* Aplicación móvil nativa.
* Recomendaciones basadas en inteligencia artificial.

### 1.1.3 Definiciones, acrónimos y abreviaturas
* **RF**: Requisito Funcional.
* **RNF**: Requisito No Funcional.
* **RS**: Requisito de Seguridad.
* **RI**: Requisito de Interfaz.
* **HU**: Historia de Usuario.
* **UC**: Caso de Uso.
* **API REST**: Arquitectura de comunicación basada en HTTP.
* **JWT (JSON Web Token)**: Estándar para autenticación y autorización segura.
* **DB (Database)**: Base de datos.
* **CRUD**: Operaciones de Crear, Leer, Actualizar y Eliminar.
* **Auth Service**: Microservicio encargado de la gestión de autenticación y autorización.
* **Product Service**: Microservicio encargado de la gestión de productos.
* **Cart Service**: Microservicio encargado de la gestión del carrito de compras.
* **Order Service**: Microservicio encargado de la gestión de pedidos.
* **Payment Service**: Microservicio encargado de la gestión de pagos.
* **API Gateway**: Punto único de entrada para las solicitudes del sistema.
* **Docker**: Plataforma de contenedorización utilizada para desplegar los servicios.
* **PostgreSQL**: Sistema gestor de bases de datos relacional utilizado por los servicios.

### 1.1.4 Referencias
IEEE Computer Society. IEEE Std 830-1998: IEEE Recommended Practice for Software Requirements Specifications. IEEE, 1998.
* Next.js Documentation. Disponible en:
https://nextjs.org/docs
* Angular Documentation. Disponible en:
https://angular.dev
* NestJS Documentation. Disponible en:
https://docs.nestjs.com
* Spring Boot Documentation. Disponible en:
https://docs.spring.io/spring-boot/docs/current/reference/html/
* PostgreSQL Documentation. Disponible en:
https://www.postgresql.org/docs/
* Docker Documentation. Disponible en:
https://docs.docker.com
* JSON Web Token (JWT) - RFC 7519. Disponible en:
https://datatracker.ietf.org/doc/html/rfc7519
* OpenAPI Specification. Disponible en:
https://swagger.io/specification/
* Ley 1581 de 2012 - Régimen General de Protección de Datos Personales (Colombia). Disponible en:
https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981
* Decreto 1377 de 2013 - Reglamentación parcial de la Ley 1581 de 2012. Disponible en:
https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=53646
* PostgreSQL Global Development Group. PostgreSQL Relational Database Management System.
OWASP Foundation. OWASP Top 10 Web Application Security Risks. Disponible en:
https://owasp.org/www-project-top-ten/
* REST Architectural Style. Representational State Transfer (REST). Disponible en:
https://restfulapi.net

### 1.1.5 Visión general del documento
El presente documento contiene:

1. **Especificación de Requisitos de Software (SRS)**
    * Propósito y alcance del sistema.
    * Descripción general de la solución.
    * Requisitos funcionales (RF).
    * Requisitos no funcionales (RNF).
    * Requisitos de seguridad (RS).
    * Requisitos de interfaz (RI).
    * Restricciones del sistema.
    * Arquitectura general de la solución.
2. **Historias de Usuario**
    * Identificador único.
    * Rol involucrado.
    * Narrativa de la historia.
    * Criterios de aceptación.
    * Priorización.
    * Relación con requisitos funcionales y no funcionales.
3. **Casos de Uso**
    * Especificación detallada.
    * Actores involucrados.
    * Flujos principales y alternativos.
    * Reglas de negocio.
    * Precondiciones y postcondiciones.
    * Relación con requisitos y criterios de aceptación.
4. **Matriz de Trazabilidad**
    * Relación entre requisitos, historias de usuario, casos de uso y pruebas.
    * Seguimiento del cumplimiento de los objetivos funcionales y técnicos del proyecto.

## 1.2.1 Perspectiva del producto

Cartify B es una plataforma de comercio electrónico desarrollada bajo una arquitectura de microservicios, diseñada para permitir a los clientes explorar productos, gestionar carritos de compra, realizar pedidos y efectuar pagos de manera segura y eficiente.

La solución está compuesta por dos aplicaciones frontend: una aplicación web para clientes desarrollada en Next.js y un panel administrativo desarrollado en Angular. Ambas aplicaciones se comunican mediante peticiones HTTP con un API Gateway, encargado de centralizar el acceso a los diferentes microservicios del sistema.

La lógica de negocio se encuentra distribuida en los siguientes microservicios:

- **Auth Service (NestJS):** gestión de usuarios, autenticación y autorización mediante JWT.
- **Product Service (Spring Boot):** administración de categorías, catálogo de productos e inventario.
- **Cart Service (NestJS):** gestión del carrito de compras.
- **Order Service (NestJS):** gestión de pedidos y seguimiento de estados.
- **Payment Service (Spring Boot):** procesamiento y registro de pagos.

Cada microservicio posee su propia base de datos PostgreSQL, garantizando independencia, escalabilidad y desacoplamiento entre los diferentes componentes del sistema.

La comunicación entre los frontends y los microservicios se realiza mediante APIs REST a través del API Gateway, permitiendo una arquitectura modular y preparada para futuros despliegues en contenedores Docker y plataformas cloud.

En conjunto, la arquitectura proporciona una experiencia fluida tanto para los clientes que realizan compras como para los administradores encargados de gestionar categorías, productos, pedidos y pagos dentro de la plataforma.

### Arquitectura General de Cartify B

![Arquitectura General de Cartify B](../Imagenes/Imagen_SRS.png)

**Figura 1.** Arquitectura general de la plataforma Cartify B basada en microservicios.

## 1.2.2 Funciones del producto

El sistema provee las siguientes funciones principales, descritas a nivel alto:

### Registro y Autenticación de Usuarios

Permite a los usuarios registrarse en la plataforma mediante correo electrónico, ingresando información básica como nombres, apellidos, correo electrónico y contraseña. Incluye inicio de sesión seguro mediante autenticación basada en JWT, así como gestión de roles para clientes y administradores.

### Gestión de Categorías

Permite a los administradores crear, editar, actualizar y eliminar categorías de productos. Las categorías permiten organizar el catálogo y facilitar la búsqueda y navegación de los clientes.

### Gestión de Productos

Permite a los administradores crear, editar, actualizar y eliminar productos del catálogo. Cada producto podrá contener información como nombre, descripción, precio, stock, imagen representativa y categoría asociada.

### Catálogo y Búsqueda de Productos

Permite a los clientes navegar por el catálogo disponible, consultar detalles de los productos y realizar búsquedas o filtrados por categoría para localizar artículos específicos dentro de la plataforma.

### Gestión del Carrito de Compras

Permite a los clientes agregar productos al carrito, modificar cantidades, eliminar artículos y visualizar el resumen de compra antes de generar un pedido.

### Gestión de Pedidos

Permite a los clientes generar pedidos a partir de los productos almacenados en el carrito de compras. Asimismo, permite consultar el historial y estado de los pedidos realizados.

### Gestión de Pagos

Permite registrar y procesar pagos asociados a los pedidos generados por los clientes, manteniendo un historial de transacciones y estados de pago.

### Administración del Sistema

Permite a los administradores gestionar categorías, productos, inventario, pedidos, pagos y administrar la información general del sistema mediante un panel administrativo dedicado.

### Funciones opcionales a futuro

Se consideran futuras integraciones para ampliar las capacidades del sistema, entre ellas:

- Integración con pasarelas de pago externas.
- Gestión de cupones y promociones.
- Sistema de notificaciones por correo electrónico.
- Seguimiento logístico de pedidos.
- Aplicación móvil nativa.
- Motor de recomendaciones de productos.
- Integración con servicios de analítica y reportes.

---

## 1.2.3 Características de los usuarios

### Cliente

**Perfil:** Usuario interesado en explorar productos, realizar compras y gestionar pedidos dentro de la plataforma.

**Habilidades:** Manejo básico de aplicaciones web, navegación por catálogos digitales y uso de plataformas de comercio electrónico.

### Administrador

**Perfil:** Usuario responsable de la administración de la plataforma, categorías, catálogo de productos, inventario, pedidos y pagos.

**Habilidades:** Conocimientos básicos o intermedios de gestión de sistemas, administración de categorías, inventarios y operación de plataformas web.

---

## 1.2.4 Restricciones

### Técnicas

- La aplicación cliente deberá desarrollarse utilizando Next.js.
- El panel administrativo deberá desarrollarse utilizando Angular.
- Los microservicios Auth Service, Cart Service y Order Service deberán desarrollarse utilizando NestJS.
- Los microservicios Product Service y Payment Service deberán desarrollarse utilizando Spring Boot.
- La comunicación entre componentes deberá realizarse mediante APIs REST.
- Cada microservicio deberá contar con su propia base de datos PostgreSQL.
- La autenticación deberá implementarse mediante JSON Web Tokens (JWT).
- La solución deberá ser compatible con contenedores Docker.

### Legales

- Cumplimiento de la Ley 1581 de 2012 y del Decreto 1377 de 2013 relacionados con la protección de datos personales en Colombia.
- Protección de credenciales mediante almacenamiento seguro y cifrado de contraseñas.
- Tratamiento adecuado de la información personal de los usuarios conforme a la normativa vigente.

### De negocio

- Existirán únicamente dos roles dentro del sistema: Cliente y Administrador.
- Solo los administradores podrán gestionar categorías, productos, inventario, pedidos y pagos desde el panel administrativo.
- Los clientes únicamente podrán realizar operaciones relacionadas con compras y gestión de sus propios pedidos.
- Los pagos deberán estar asociados a un pedido previamente generado.
- Cada pedido deberá estar vinculado a un único cliente.
- Los productos deberán estar asociados obligatoriamente a una categoría existente.
- El proyecto será desarrollado bajo una arquitectura de microservicios para facilitar la escalabilidad, mantenibilidad y despliegue independiente de cada servicio.

---

## 1.2.5 Supuestos y dependencias

### Supuestos

- Los usuarios cuentan con acceso a internet para utilizar la plataforma.
- Los clientes poseen conocimientos básicos sobre navegación web y compras en línea.
- Los administradores cuentan con conocimientos básicos sobre gestión de categorías, productos e inventario.
- Los navegadores web modernos son compatibles con las tecnologías utilizadas por la plataforma.
- Los servicios y bases de datos estarán disponibles durante la operación normal del sistema.
- La infraestructura permitirá la ejecución de contenedores Docker para los distintos microservicios.

### Dependencias

- Disponibilidad de conexión a internet para acceder a la plataforma.
- Disponibilidad de PostgreSQL para el almacenamiento de datos.
- Disponibilidad del servicio JWT para autenticación y autorización de usuarios.
- Disponibilidad de Docker para el despliegue y ejecución de los servicios.
- Disponibilidad de los servicios de correo electrónico para futuras funcionalidades de recuperación de contraseña y notificaciones.
- Disponibilidad de los diferentes microservicios para garantizar el funcionamiento integral del sistema.
- Comunicación correcta entre el API Gateway y los microservicios mediante APIs REST.

---

# 1.3 Requisitos específicos

## 1.3.2 Funciones del sistema (Requisitos Funcionales - RF)

| ID | Descripción | Prioridad | Criterio de aceptación |
|------|------------|------------|------------|
| RF-01 | El sistema debe permitir el registro de usuarios mediante nombres, apellidos, correo electrónico y contraseña. | Alta | Al completar el formulario con datos válidos, el usuario queda registrado en la plataforma. |
| RF-02 | El sistema debe permitir el inicio de sesión mediante correo electrónico y contraseña. | Alta | Dadas credenciales válidas, el sistema genera un token JWT y concede acceso. |
| RF-03 | El sistema debe permitir la gestión de roles de usuario (Administrador y Cliente). | Alta | Cada usuario accede únicamente a las funcionalidades permitidas para su rol. |
| RF-04 | El administrador debe poder crear categorías de productos. | Alta | Al guardar una categoría válida, esta queda disponible para asociar productos. |
| RF-05 | El administrador debe poder editar categorías existentes. | Alta | Los cambios realizados se reflejan inmediatamente en el catálogo. |
| RF-06 | El administrador debe poder eliminar categorías que no tengan productos asociados. | Alta | La categoría es eliminada correctamente del sistema. |
| RF-07 | El administrador debe poder crear productos indicando nombre, descripción, precio, stock, categoría e imagen. | Alta | Al guardar el producto, este queda disponible en el catálogo. |
| RF-08 | El administrador debe poder editar la información de los productos existentes. | Alta | Los cambios realizados se reflejan inmediatamente en el catálogo. |
| RF-09 | El administrador debe poder eliminar productos del sistema. | Alta | El producto deja de estar disponible para los clientes. |
| RF-10 | El sistema debe mostrar un catálogo general de productos disponibles. | Alta | Los clientes pueden visualizar todos los productos registrados. |
| RF-11 | El sistema debe permitir buscar productos por nombre o categoría. | Alta | El catálogo muestra únicamente los productos que coinciden con el criterio de búsqueda. |
| RF-12 | El cliente debe poder consultar el detalle completo de un producto. | Alta | Se muestran nombre, descripción, precio, stock, categoría e imagen del producto. |
| RF-13 | El cliente debe poder agregar productos al carrito de compras. | Alta | El producto aparece en el carrito con la cantidad seleccionada. |
| RF-14 | El cliente debe poder modificar la cantidad de productos en el carrito. | Alta | El total del carrito se actualiza correctamente. |
| RF-15 | El cliente debe poder eliminar productos del carrito. | Alta | El producto deja de aparecer en el carrito. |
| RF-16 | El cliente debe poder generar pedidos a partir del contenido del carrito. | Alta | Se crea un pedido con estado PENDING. |
| RF-17 | El cliente debe poder consultar el historial de sus pedidos. | Alta | El sistema muestra todos los pedidos asociados al usuario. |
| RF-18 | El sistema debe permitir registrar pagos asociados a un pedido. | Alta | El pago queda vinculado al pedido correspondiente. |
| RF-19 | El administrador debe poder consultar los pedidos registrados en la plataforma. | Alta | Se muestran los pedidos con sus respectivos estados. |
| RF-20 | El administrador debe poder actualizar el estado de los pedidos. | Alta | El nuevo estado queda registrado y visible para el cliente. |

---

## 1.3.3 Rendimiento (Requisitos No Funcionales - Performance)

- **RNF-P01:** El tiempo de respuesta para operaciones de consulta no debe superar los 2 segundos en condiciones normales de uso.
- **RNF-P02:** El tiempo de autenticación de usuarios no debe superar los 3 segundos.
- **RNF-P03:** El catálogo de productos debe cargarse en menos de 2 segundos para el 95% de las solicitudes.
- **RNF-P04:** La creación de pedidos no debe superar los 3 segundos desde la confirmación de compra.
- **RNF-P05:** El sistema debe soportar al menos 100 usuarios concurrentes durante las pruebas de carga iniciales.
- **RNF-P06:** Los microservicios deben ser capaces de ejecutarse de manera independiente sin afectar la disponibilidad de los demás servicios.

---

## 1.3.4 Lógica de datos / Base de datos

### Microservicio: Auth Service

#### users

- id (UUID, PK)
- first_name (string)
- last_name (string)
- email (string, unique)
- password_hash (string)
- role (enum: ADMIN, CUSTOMER)
- created_at (timestamp)
- updated_at (timestamp)

---

### Microservicio: Product Service

#### categories

- id (UUID, PK)
- name (string)
- description (string)
- created_at (timestamp)
- updated_at (timestamp)

#### products

- id (UUID, PK)
- name (string)
- description (text)
- price (decimal)
- stock (integer)
- image_url (string)
- category_id (UUID)
- created_at (timestamp)
- updated_at (timestamp)

---

### Microservicio: Cart Service

#### carts

- id (UUID, PK)
- user_id (UUID)
- created_at (timestamp)
- updated_at (timestamp)

#### cart_items

- id (UUID, PK)
- cart_id (UUID)
- product_id (UUID)
- quantity (integer)

---

### Microservicio: Order Service

#### orders

- id (UUID, PK)
- user_id (UUID)
- total_amount (decimal)
- status (enum: PENDING, PAID, CANCELLED)
- created_at (timestamp)
- updated_at (timestamp)

#### order_items

- id (UUID, PK)
- order_id (UUID)
- product_id (UUID)
- quantity (integer)
- unit_price (decimal)

---

### Microservicio: Payment Service

#### payments

- id (UUID, PK)
- order_id (UUID)
- amount (decimal)
- payment_method (string)
- status (enum: PENDING, SUCCESS, FAILED)
- created_at (timestamp)

---

### Relaciones clave

- User (Auth Service) 1:N Orders.
- User (Auth Service) 1:1 Cart.
- Category 1:N Products.
- Cart 1:N Cart Items.
- Product 1:N Cart Items.
- Order 1:N Order Items.
- Product 1:N Order Items.
- Order 1:1 Payment.
- Cada producto pertenece a una única categoría.
- Cada categoría puede contener múltiples productos.
- Cada microservicio posee su propia base de datos PostgreSQL.
- La comunicación entre servicios se realiza mediante APIs REST a través del API Gateway.
```**`**

### Modelo de Datos de Cartify B

![Modelo de Datos de Cartify B](../Imagenes/Model_Data.png)

**Figura 2.** Modelo de datos general de la plataforma Cartify B, mostrando las entidades principales, atributos y relaciones entre los microservicios Auth Service, Product Service, Cart Service, Order Service y Payment Service.

## 1.3.5 Flujo del Cliente

### 1. Registro y Autenticación

**Registro:** El cliente crea una cuenta ingresando nombres, apellidos, correo electrónico y contraseña.

El sistema valida que el correo electrónico no exista previamente y registra al usuario con el rol CUSTOMER.

**Inicio de Sesión:** El cliente inicia sesión utilizando su correo electrónico y contraseña.

Una vez autenticado, el sistema genera un token JWT para acceder a las funcionalidades protegidas.

---

### 2. Exploración del Catálogo

El cliente puede navegar por el catálogo de productos disponibles.

Puede visualizar:

- Nombre del producto.
- Descripción.
- Precio.
- Categoría.
- Imagen.
- Disponibilidad de stock.

También puede realizar búsquedas por nombre o filtrar productos por categoría.

---

### 3. Gestión del Carrito de Compras

El cliente puede agregar productos al carrito de compras.

Desde el carrito puede:

- Visualizar productos agregados.
- Modificar cantidades.
- Eliminar productos.
- Consultar el valor total de la compra.

---

### 4. Generación de Pedidos

Una vez completada la selección de productos, el cliente puede generar un pedido.

El sistema:

- Obtiene los productos almacenados en el carrito.
- Calcula el valor total.
- Genera un pedido con estado PENDING.
- Asocia el pedido al usuario autenticado.

---

### 5. Gestión de Pagos

El cliente puede registrar el pago correspondiente a un pedido.

El sistema:

- Asocia el pago al pedido.
- Registra el método de pago seleccionado.
- Actualiza el estado del pago.
- Permite consultar el historial de pagos realizados.

---

### 6. Consulta de Historial

El cliente puede consultar:

- Historial de pedidos.
- Estado de los pedidos.
- Historial de pagos asociados.

---

### 7. Restricciones

- Solo puede acceder a sus propios pedidos.
- Solo puede acceder a su propio carrito de compras.
- No puede gestionar categorías.
- No puede crear, editar o eliminar productos.
- No puede acceder al panel administrativo.

---

## 1.3.6 Flujo del Administrador

### 1. Registro y Autenticación

El administrador inicia sesión mediante credenciales previamente registradas en el sistema.

Una vez autenticado, recibe un token JWT con permisos administrativos.

---

### 2. Gestión de Categorías

El administrador puede:

- Crear categorías.
- Editar categorías existentes.
- Eliminar categorías que no tengan productos asociados.
- Consultar todas las categorías registradas.

Las categorías son utilizadas para clasificar y organizar los productos del catálogo.

---

### 3. Gestión de Productos

El administrador puede:

- Crear productos.
- Editar productos.
- Eliminar productos.
- Gestionar inventario y stock.

Cada producto debe estar asociado a una categoría existente.

Para cada producto se registran:

- Nombre.
- Descripción.
- Precio.
- Stock.
- Imagen.
- Categoría.

---

### 4. Gestión de Pedidos

El administrador puede:

- Consultar pedidos realizados.
- Visualizar detalle de pedidos.
- Actualizar estados de pedidos.

Estados permitidos:

- PENDING
- PAID
- CANCELLED

---

### 5. Gestión de Pagos

El administrador puede:

- Consultar pagos registrados.
- Verificar estados de pago.
- Auditar transacciones asociadas a pedidos.

---

### 6. Restricciones

- No puede realizar compras como cliente desde el panel administrativo.
- No puede eliminar pedidos históricos.
- No puede registrar pagos asociados a pedidos inexistentes.
- Solo usuarios con rol ADMIN pueden acceder al panel administrativo.

---

## 1.3.7 Restricciones de diseño — plataformas, frameworks y tecnologías

### Plataformas soportadas

- Aplicación web para clientes desarrollada en Next.js.
- Panel administrativo desarrollado en Angular.
- Arquitectura basada en microservicios.

### Backend

- Auth Service desarrollado en NestJS.
- Cart Service desarrollado en NestJS.
- Order Service desarrollado en NestJS.
- Product Service desarrollado en Spring Boot.
- Payment Service desarrollado en Spring Boot.

### Base de datos

- PostgreSQL como sistema gestor de bases de datos.
- Base de datos independiente para cada microservicio.

### Infraestructura

- Contenedores Docker para empaquetado y despliegue.
- API Gateway como punto único de acceso a los servicios.

### APIs

- Comunicación mediante APIs REST.
- Intercambio de información utilizando formato JSON.

### Seguridad

- Autenticación basada en JWT.
- Control de acceso basado en roles.

### Guías UI/UX

- Interfaz web intuitiva y fácil de navegar para clientes y administradores.
- Diseño responsive compatible con navegadores web modernos.
- Uso de componentes reutilizables para mantener consistencia visual y funcional.
- Formularios accesibles, claros y consistentes en toda la plataforma.
- Navegación simple entre catálogo, carrito, pedidos y administración.
- Experiencia de usuario orientada a facilitar el proceso de compra y gestión de productos.
- Compatibilidad con los principales navegadores web: Google Chrome, Microsoft Edge y Mozilla Firefox.

## 1.3.8 Atributos del sistema (RNF)

### Seguridad

- Contraseñas almacenadas mediante algoritmos de cifrado seguros.
- Autenticación basada en JWT.
- Control de acceso mediante roles ADMIN y CUSTOMER.
- Protección de endpoints mediante mecanismos de autorización.

### Disponibilidad

- Disponibilidad mínima esperada del 99%.
- Recuperación ante fallos mediante reinicio independiente de microservicios.

### Mantenibilidad

- Arquitectura desacoplada basada en microservicios.
- Separación de responsabilidades por dominio de negocio.
- Documentación de APIs mediante OpenAPI/Swagger.
- Código organizado siguiendo buenas prácticas de desarrollo.

### Portabilidad

- Compatibilidad con Docker.
- Posibilidad de despliegue en diferentes proveedores cloud.
- Independencia tecnológica entre microservicios.

### Escalabilidad

- Capacidad de escalar servicios individualmente según la demanda.
- Separación de bases de datos por microservicio.

### Usabilidad

- Interfaz intuitiva.
- Experiencia de usuario optimizada para comercio electrónico.
- Navegación sencilla entre catálogo, carrito y pedidos.

### Localización

- Idioma inicial: Español (es-CO).

---

## 1.3.9 Requisitos de internacionalización y localización

- Formato de fecha: 05/06/2026.
- Formato monetario: Peso Colombiano (COP).
- Separadores numéricos compatibles con configuración regional colombiana.
- Preparación para internacionalización futura mediante mecanismos i18n.
- Compatibilidad completa con codificación UTF-8.

---

## 1.3.10 Requisitos legales y de privacidad

### Protección de datos personales

- Cumplimiento de la Ley 1581 de 2012.
- Cumplimiento del Decreto 1377 de 2013.
- Tratamiento adecuado de los datos personales de los usuarios.

### Seguridad de la información

- Transmisión de información mediante HTTPS.
- Protección de credenciales mediante cifrado.
- Control de acceso basado en roles.

### Consentimiento informado

- Los usuarios deberán aceptar la política de privacidad antes de registrarse.
- Los usuarios deberán aceptar los términos y condiciones de uso de la plataforma.

### Uso legal

- Prohibición de publicación de contenido ilegal o fraudulento.
- Los administradores podrán eliminar productos que incumplan las políticas de la plataforma.
- Los administradores podrán suspender cuentas que infrinjan las normas establecidas.

### Almacenamiento y transferencia de datos

- La información será almacenada en bases de datos PostgreSQL.
- Las comunicaciones entre clientes, API Gateway y microservicios deberán realizarse mediante HTTPS.

---

# 1.4 Apéndices

## Información del proyecto

**Proyecto:** Cartify B

**Versión:** 1.0

**Arquitectura:** Microservicios

**Frontend Cliente:** Next.js

**Frontend Administrativo:** Angular

**Backend:** NestJS y Spring Boot

**Base de Datos:** PostgreSQL

**Contenedorización:** Docker

---

## Responsables

- Harold Camilo Barrera Giraldo

---