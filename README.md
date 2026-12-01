# RSU Project

Sistema web de gestión RSU y backend Laravel para la aplicación Android. El panel web administra la información del servicio; la API móvil permite que la app consulte zonas y horarios, inicie sesión y acceda a sus funciones según el perfil.

## Repositorios relacionados

- **Web y API:** [rsu_project, rama `Walt`](https://github.com/ethel1312/rsu_project/tree/Walt)
- **Aplicación Android:** [rsu_app](https://github.com/ethel1312/rsu_app)
- **API móvil publicada:** `https://rsuproject-production.up.railway.app`

Las rutas de la aplicación Android se definen en `routes/api.php` bajo `/api/mobile`; los controladores están en `app/Http/Controllers/Mobile`.

## Requisitos para ejecutar localmente

- PHP 8.2 o posterior y Composer.
- Node.js y npm.
- Una base de datos configurada para Laravel (por ejemplo, MySQL).

1. Clona el repositorio y entra a la carpeta del proyecto.
2. Instala las dependencias:

   ```bash
   composer install
   npm install
   ```

3. Copia `.env.example` como `.env`, configura la conexión a la base de datos y genera la clave:

   ```bash
   php artisan key:generate
   ```

4. Crea las tablas y compila los recursos del panel:

   ```bash
   php artisan migrate
   npm run build
   ```

5. Inicia el servidor local:

   ```bash
   php artisan serve
   ```

Abre la dirección local que muestra Artisan. Para utilizar la API local desde Android, configura en la app la dirección de este servidor, sin agregar `/api`.

## Despliegue de la API móvil en Railway

El archivo `railway.json` configura Railway para construir `deploy/mobile/Dockerfile`. Esa imagen expone las rutas `/api/mobile/*` y la comprobación `/up`; está destinada al backend de la app Android.

La guía completa de publicación, variables de entorno, conexión MySQL, migraciones y comprobación de salud está en [`docs/app-movil.md`](docs/app-movil.md). La URL pública configurada para la app es `https://rsuproject-production.up.railway.app`.

Para desplegar cambios del código actualizado, selecciona este repositorio y la rama `Walt` en el servicio de Railway. No subas el archivo `.env` ni credenciales al repositorio; configura los valores privados como variables del servicio.

## Aplicación Android

La app móvil tiene su propio repositorio y sus instrucciones de ejecución y generación del APK en el [README de rsu_app](https://github.com/ethel1312/rsu_app#readme).
