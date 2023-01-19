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

Clonar repositorio

`git clone https://github.com/alonsofdez23/cross-performance.git`

Instalar paquetes composer

`composer install`

Instalar paquetes npm y aplicarlos

`npm install`

`npm run dev`

Generar key

`php artisan key:generate`

Aplicar migraciones

`php artisan migrate`

Crear enlace simbólico en public/storage

php artisan storage:link

Reconstruir `.env`

Arrancamos servidor

`php artisan serve`

# 6. Manual de usuario