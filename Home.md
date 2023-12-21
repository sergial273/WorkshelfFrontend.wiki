**# Workshelf - Plataforma de Préstamo de Libros**

Introducción

En respuesta al creciente interés por la lectura entre los colaboradores de T-Systems en los últimos meses, se ha creado la plataforma web "Workshelf". Esta aplicación tiene como objetivo facilitar el préstamo e intercambio de libros entre los empleados para fomentar el hábito de la lectura. Workshelf permite a los usuarios registrar, intercambiar y reservar libros, así como dejar valoraciones y comentarios sobre las obras.

Tecnologías Utilizadas

La plataforma Workshelf está construida con las siguientes tecnologías:

Backend (Spring Framework)
Lenguaje de Programación: Java 17
Framework: Spring Framework 3.0.6
Gestor de Dependencias: Maven 4.0.0
Base de Datos: MySQL 8.1
Dependencias: (entre otras)
spring-boot-starter-data-jpa
spring-boot-starter-security
spring-boot-starter-web
spring-boot-devtools
spring-boot-starter-tomcat
spring-boot-starter-test
spring-security-test
springdoc-openapi-starter-webmvc-ui
jwt-api, jwt-impl, jwt-jackson
json, mysql-connector-j, lombok, hibernate-validator
Frontend (Angular)
Framework: Angular 17
Gestión de Dependencias: npm
Estilo y Maquetación: CSS, HTML, Bootstrap
Deploy
Backend: Railway
Frontend: AWS Amplify
Integración Continua/Despliegue Continuo
Heroku
IDE
Eclipse
Visual Studio Code
Repositorio
GitHub
Funcionalidades

La plataforma Workshelf ofrece las siguientes funcionalidades:

Para usuarios no registrados:
Buscar libros
Visualizar el listado de libros
Ver el detalle de cada libro
Registrarse en la aplicación
Para usuarios registrados (USER_ROLE):
CRUD de su perfil
Búsqueda de libros y usuarios
Reserva de libros
Valoración y comentario de libros reservados
CRUD de sus propios libros
Para administradores (ADMIN_ROLE):
Además de las funciones de los usuarios registrados, los administradores pueden:
Modificar y eliminar todos los libros
Gestionar la eliminación de comentarios y usuarios
Enlaces del Proyecto

Repositorio Frontend:
GitHub - Workshelf Frontend
Repositorio Backend:
GitHub - BackendWorkshelf
Base de Datos

La base de datos MySQL de "Workshelf" es esencial para la gestión de la información relacionada con los libros, usuarios, editoriales, valoraciones y reservas.

Modelo de Datos

El modelo de datos define la estructura de la aplicación, organizando la información en tablas como:

Editoriales
Usuarios
Libros
Valoraciones
Reservas
Estas tablas están interrelacionadas para capturar eficientemente la información clave.

Gestión de Reservas y Devoluciones

La gestión de reservas y devoluciones permite a los usuarios registrados reservar libros, con detalles como la duración de la reserva y la posibilidad de marcar libros como "recuperados" una vez devueltos.

Gestión de Usuarios y Roles

La aplicación tiene tres roles de usuario: Usuario no registrado, Usuario registrado (USER_ROLE) y Administrador (ADMIN_ROLE). Cada rol tiene funciones específicas para garantizar una experiencia personalizada y segura.

Para obtener información detallada sobre las funcionalidades y roles de cada usuario, consulte la sección correspondiente en la documentación completa del proyecto.

Mejoras Futuras

La plataforma Workshelf está en constante desarrollo y evolución. Algunas mejoras futuras que se están considerando incluyen:

Añadir la posibilidad de crear grupos de usuarios para compartir libros entre sí.
Ofrecer la posibilidad de comprar libros directamente desde la aplicación.
Traducir la aplicación a otros idiomas.
Estas mejoras se basarán en los comentarios y sugerencias de los usuarios.