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

* PHP 8.0.22
* Composer 2.2.9
* NodeJS 17.3.0
* NPM 8.3.0
* PostgreSQL 12.12

## Instalación

* Clonar repositorio

`git clone https://github.com/alonsofdez23/cross-performance.git`

* Instalar paquetes composer

`composer install`

* Instalar paquetes npm y aplicarlos

`npm install`

`npm run dev`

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

<img width="1274" alt="Captura de pantalla 2023-01-19 a las 23 44 08" src="https://user-images.githubusercontent.com/1103229/213579260-04b491ef-b853-488f-ac80-84bde0e8a0d9.png">

## Chat

Mensajería instantánea disponible para todos los usuarios registrados en la aplicación. Los monitores y administradores podrán ver el email de los usuarios mientras que el resto solo verán el nombre aunque podrán buscar y filtrar los usuarios por su email si lo conocen.

<img width="1274" alt="Captura de pantalla 2023-01-20 a las 18 08 58" src="https://user-images.githubusercontent.com/1103229/213761073-4cce9fa2-41c0-4225-99b0-ef1bb53a5497.png">

## Pagos

Pasarela de pago por modalidad de suscripción. Podrá agregar métodos de pago y verlos listado con la opción de utilizar como predeterminado uno de ellos. Y por último un listado de todas las facturas de sus correspondientes pagos.

![localhost_8000_billing](https://user-images.githubusercontent.com/1103229/213580422-09e021d1-c08e-45ea-8a5e-87fb911c49bc.png)

#  7. Diagrama

![CrossPerformanceSinFondo](https://user-images.githubusercontent.com/1103229/213762946-185e17de-2100-47b6-be1f-79d504ad9b5b.png)
