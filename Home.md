# Guía general

1. Descripción general del proyecto
2. Funcionalidad principal de la aplicación
3. Objetivos generales
4. Elemento de innovación
5. Instrucciones de instalación
6. Manual de usuario
7. Diagrama
8. Decisiones adoptadas
9. Dificultades encontradas
10. Conclusiones

# 1. Descripción general del proyecto

Plataforma para gestión de reserva de clases y gestión interna de centros deportivos.

# 2. Funcionalidad principal de la aplicación

La aplicación permitirá a los usuarios registrase y loguearse. Estos usuarios podrán reservar clase en tramos horarios establecidos previamente por el propietario del centro deportivo. Los usuarios tendrán sus perfiles donde pondrán tener sus datos personales, marcas personales y objetivos.

# 3. Objetivos generales

Como administrador establecer franjas horarias para reservar clases, control total de los usuarios, gestión interna de los pagos, etc.

Como usuario poder rellenar y actualizar sus datos personales, reservar horas de clase, etc.

* Objetivo: "gestionar las reservas de clase de los usuarios".
* Casos de uso: 
	- Invitados: "registrarse".
	- Alumnos: "iniciar sesión", "cerrar sesión", "reservar clase", "eliminar reserva de clase", "editar perfil personal", "borrar perfil personal", "ver a otro usuario".
	- Administrador: "iniciar sesión", "cerrar sesión", "editar un perfil", "borrar una cuenta", "buscar usuarios", "ver a otro usuario", "ver pagos facturados".

# 4. Elemento innovación

* Pasarela de pago con Laravel Cashier a través de API de Stripe
* Mensajería instantánea a través de Laravel echo y soportado en la API de Pusher para el sistema de notificaciones.
* Administración de clases a través de FullCalendarJS en comunicación con Livewire.

# 5. Instrucciones de instalación

## Requisitos

* Laravel Framework 9.48.0
* PHP 8.2.3
* Composer 2.5.4
* NodeJS 19.7.0
* NPM 9.5.0
* PostgreSQL 14.7

## Instalación

* Clonar repositorio

`git clone https://github.com/alonsofdez23/cross-performance.git`

* Instalar paquetes composer

`composer install`

* Instalar paquetes npm y aplicarlos

`npm install`

`npm run dev`

* Copiamos .env

`cp .env.example .env`

* Generar key

`php artisan key:generate`

* Aplicar migraciones

`php artisan migrate`

* Crear enlace simbólico en public/storage

`php artisan storage:link`

* Reconstruir `.env`

* Arrancamos servidor

`php artisan serve`

* Activamos el sistema de cola para que funcione en las notificaciones implementadas

`php artisan queue:work`

# 6. Manual de usuario

## Landing page

Página de inicio desde donde poder iniciar sesión o registrarse.

<img width="1274" alt="Captura de pantalla 2023-01-19 a las 18 58 53" src="https://user-images.githubusercontent.com/1103229/213524335-93b30bff-7a4d-432a-bc79-e2a2fe54510f.png">

## Dashboard

Menú inicial donde se muestra las secciones de la aplicación.

<img width="1274" alt="Captura de pantalla 2023-01-19 a las 19 04 02" src="https://user-images.githubusercontent.com/1103229/213524823-d9c65b50-dd50-4413-bfdf-b3895c8cb24d.png">

## Clases

Listado de clases ordenados por horas y paginados por días. En cada hora de clase aparecerá el monitor que la imparte, número de plazas disponibles y entrenamiento vinculado a este si lo tuviera. Se listan los atletas apuntados a cada clase con sus respectivos avatares y tiene un botón dinámico que dejará apuntarse a los atletas si hay vacantes en la clase y si aún no ha comenzado o pasado la clase.

<img width="1280" alt="Captura de pantalla 2023-01-31 a las 17 54 10" src="https://user-images.githubusercontent.com/1103229/215829525-1c2d9ed6-d72b-49aa-8642-b2851776a9e9.png">

## Chat

Mensajería instantánea disponible para todos los usuarios registrados en la aplicación. Los monitores y administradores podrán ver el email de los usuarios mientras que el resto solo verán el nombre aunque podrán buscar y filtrar los usuarios por su email si lo conocen.

<img width="1274" alt="Captura de pantalla 2023-01-20 a las 18 08 58" src="https://user-images.githubusercontent.com/1103229/213761073-4cce9fa2-41c0-4225-99b0-ef1bb53a5497.png">

## Pagos

Pasarela de pago por modalidad de suscripción. Podrá agregar métodos de pago y verlos listado con la opción de utilizar como predeterminado uno de ellos. Y por último un listado de todas las facturas de sus correspondientes pagos.

![localhost_8000_billing](https://user-images.githubusercontent.com/1103229/213580422-09e021d1-c08e-45ea-8a5e-87fb911c49bc.png)

## Usuarios (Administrador/Propietario centro deportivo)

Listado de usuarios con sus respectivos roles donde añadirles o asignarles roles además de crear usuarios o borrarlos.

<img width="1274" alt="Captura de pantalla 2023-01-24 a las 14 27 59" src="https://user-images.githubusercontent.com/1103229/214308906-46403568-4c6b-4d85-a031-a5bb21dcc9c0.png">

## Roles (Administrador/Propietario centro deportivo)

Listado de roles con sus usuarios asignados con posibilidad a crear nuevos roles o eliminarlos.

<img width="1274" alt="Captura de pantalla 2023-01-24 a las 14 28 23" src="https://user-images.githubusercontent.com/1103229/214309246-3b5b8f89-fa2f-47ad-8834-3b7b4032dc4d.png">

## Calendario (Administrador/Propietario centro deportivo)

Calendario donde definir horarios de clases impartidas o borrar estas. Asignación de clases con sistema de drag and drop con un listado de monitores y propietarios.

<img width="1274" alt="Captura de pantalla 2023-01-24 a las 14 32 39" src="https://user-images.githubusercontent.com/1103229/214310842-d91ca7f7-af1c-47a5-9345-14e565fbc842.png">

## Barra navegación (Atleta)

Navbar dinámica donde aparece una alerta en el caso de que no tengas una suscripción activa.

<img width="646" alt="Captura de pantalla 2023-01-24 a las 14 49 17" src="https://user-images.githubusercontent.com/1103229/214312323-2940fad0-64b9-47cd-9655-eb94edeca5ac.png">

## Barra navegación (Administrador/Propietario centro deportivo)

Navbar con las secciones disponibles para el administrador o propietario con un botón para salir de este.

<img width="646" alt="Captura de pantalla 2023-01-24 a las 14 50 04" src="https://user-images.githubusercontent.com/1103229/214312658-4c8cf855-81b8-4613-8a8e-8ab45070b6b9.png">

#  7. Diagrama

![CrossPerformanceBgLess](https://user-images.githubusercontent.com/1103229/214306502-be283c88-1b54-4e1e-bfcc-3c67c00b6560.png)

# 8. Decisiones adoptadas

* Cada sección de la aplicación es single page apoyándome en [Alpine.js](https://alpinejs.dev/) y [Livewire](https://laravel-livewire.com/) haciendo la experiencia de usuario mucho más fluida e intuitiva.
* Uso de la librería [Pikaday](https://pikaday.com/) junto con [Moment.js](https://momentjs.com/) para el manejo de datetimes.
* Uso de la librería [Laravel Echo](https://github.com/laravel/echo) a través de la API de [Pusher](https://pusher.com/) para establecer comunicación bidireccional a través de websockets.
* Implementado sistema de [colas de Laravel](https://laravel.com/docs/9.x/queues) para eliminar el delay en el renderizado del chat.
* Uso de la API de [Stripe](https://stripe.com/docs/api) con el paquete de [Laravel Cashier](https://laravel.com/docs/9.x/billing) para implementar la pasarela de pago.
* Generación de facturas con la librería [Dompdf](https://github.com/dompdf/dompdf).
* Uso de la librería [FullCalendar](https://fullcalendar.io/) para manejar el horario de clases de manera sencilla, rápida e intuitiva con su alto grado de personalización.

# 9. Dificultades encontradas

Al tener la idea previa de la aplicación muy definida me vi prácticamente obligado al uso de librerías externas y paquetes de Laravel para implementar lo más fiel posible mi concepto de la aplicación. Esto me ha llevado a gastar gran parte del tiempo total invertido en estar constantemente recurriendo a la documentación de APIs, librerías y paquetes de Laravel. Ha sido complicado buscar una sinergia entre ciertas versiones de algunas librerías y buscar la manera de usarlo en conjunto con Livewire.

Asegurar la consistencia en el uso de timestamp de la base de datos al manejar estos desde diversas librerías implementadas en el proyecto ha sido dificultoso, aunque la librería de [Carbon](https://carbon.nesbot.com/) me ha facilitado el trabajo.

También fue complicado hacer el servicio de mensajería en tiempo real con el uso de [Laravel Echo](https://github.com/laravel/echo) y la API de [Pusher](https://pusher.com/).

Fue dificultoso elegir como usar la librería de [FullCalendar](https://fullcalendar.io/) de entre todas las posibilidades que te ofrece para finalmente optar por un sistema de drag and drop para que fuera más intuitivo y que no fuera tedioso definir múltiples clases en el calendario.

# 10. Conclusiones

Me ha gustado bastante descubrir las posibilidades que te brinda un framework como Laravel para desarrollar tu aplicación e implementar ideas complejas con relativa facilidad gracias a sus paquetes y compatibilidad con librerías.

Dado que he trabajado en el sector y conozco a muchos propietarios de centros deportivos sé de primera mano las carencias de estos y funcionalidades de las que carecen las aplicaciones que usan. Es por esto que me ha quedado por implementar muchas funciones que por falta de tiempo y experiencia no están presentes en el proyecto. A pesar de esto, la función principal y crucial para la gestión de clases la cumple de manera sencilla e intuitiva para propietarios y clientes.

Aprendí bastante en el transcurso del desarrollo de la aplicación y ha sido satisfactorio ver cómo la aplicación podría ser útil para su uso real.