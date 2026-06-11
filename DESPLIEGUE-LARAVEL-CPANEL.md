# Despliegue del Backend Laravel 12 en cPanel — `api.integridaddemocratica.com.pe`

Guía de despliegue del API (Laravel 12 + Filament + Sanctum + Cloudinary) en
hosting compartido cPanel.

> **Resumen del análisis:** la app **no requiere worker de colas ni cron**
> (nada implementa `ShouldQueue`, no hay scheduler). Los puntos críticos son:
> (1) cambiar SQLite → MySQL, (2) añadir el dominio del frontend al CORS,
> (3) credenciales de Cloudinary, (4) `APP_URL` de producción.

---

## 1. Estructura final de carpetas

El código Laravel va **FUERA** de `public_html`. El subdominio apunta a su
carpeta `public/`.

```
/home/USUARIO_CPANEL/
│
├── public_html/                 ← FRONTEND Next.js (otro despliegue)
│
└── laravel_api/                 ← BACKEND Laravel (raíz del proyecto)
    ├── app/
    │   ├── Exports/             OrdersExport (maatwebsite/excel → ext-zip,gd)
    │   ├── Filament/            Panel admin en /admin
    │   ├── Http/Controllers/Api/   Auth, Product, Category, Order...
    │   ├── Mail/                OrderConfirmationMail (SÍNCRONO)
    │   ├── Models/
    │   └── Notifications/       NewOrderNotification (BD, síncrono)
    ├── bootstrap/
    │   └── cache/               (debe ser escribible 775)
    ├── config/                  cors.php, filesystems.php, sanctum.php...
    ├── database/migrations/     users(+sessions), cache, jobs, products...
    ├── public/                  ← DOCUMENT ROOT del subdominio
    │   ├── index.php
    │   ├── .htaccess
    │   ├── css/ js/ fonts/      (assets Filament ya publicados)
    │   └── storage  → symlink a ../storage/app/public
    ├── resources/
    ├── routes/                  api.php, web.php, console.php
    ├── storage/                 (TODO el árbol escribible 775)
    │   ├── app/public/
    │   ├── framework/{cache,sessions,views}/
    │   └── logs/
    ├── vendor/                  (subir si no hay Composer en el server)
    ├── .env                     ← copiar de .env.production y completar
    └── artisan
```

### Configurar el subdominio (cPanel → Domains/Subdomains)

- **Subdomain:** `api`
- **Domain:** `integridaddemocratica.com.pe`
- **Document Root:** `/home/USUARIO_CPANEL/laravel_api/public`

> Si cPanel obliga a que el docroot esté dentro de `public_html`, crea el
> subdominio con docroot `public_html/api` y mueve **solo** el contenido de
> `public/` allí, editando en `index.php` las dos rutas `require` para que
> apunten a `../laravel_api/vendor/autoload.php` y
> `../laravel_api/bootstrap/app.php`. La opción recomendada es el docroot
> directo a `laravel_api/public`.

---

## 2. Cambios de código necesarios ANTES de subir

### 2.1 CORS — `config/cors.php`  (OBLIGATORIO)

`allowed_origins` **no** incluye el dominio de producción. Reemplaza el array:

```php
'allowed_origins' => [
    'https://integridaddemocratica.com.pe',
    'https://www.integridaddemocratica.com.pe',
    // dev opcional:
    'http://localhost:3000',
    'http://127.0.0.1:3000',
],
```

> Sin esto, el navegador bloquea las llamadas del frontend y el catálogo
> aparece vacío. `supports_credentials` puede quedar en `false`: el storefront
> usa tokens Bearer (Sanctum), no cookies.

### 2.2 `.env`

Copia `.env.production` → `.env` en el servidor y completa los valores
`<<< CAMBIAR >>>` (DB, Cloudinary, correo, ADMIN_PASSWORD).

---

## 3. Lista de comandos artisan (en orden)

Ejecutar vía cPanel → **Terminal** (o SSH), dentro de `~/laravel_api`:

```bash
# 1) Dependencias de producción (si hay Composer; si no, sube vendor/)
composer install --no-dev --optimize-autoloader

# 2) Clave de aplicación
php artisan key:generate

# 3) Migraciones (crea users, sessions, cache, jobs, products, orders, ...)
php artisan migrate --force

# 4) Usuario admin de Filament (/admin)  — usa ADMIN_* del .env
php artisan db:seed --class=Database\\Seeders\\AdminUserSeeder --force
#   alternativa equivalente:  php artisan merch:admin

# 5) Catálogo mínimo de prueba (OPCIONAL)
php artisan merch:catalog

# 6) Enlace de storage (imágenes locales / preview admin)
php artisan storage:link

# 7) Assets del panel Filament (re-publicar por si acaso)
php artisan filament:assets

# 8) Cachés de producción (acelera y fija config)
php artisan config:cache
php artisan route:cache
php artisan view:cache

# 9) Verificación rápida del estado de datos
php artisan merch:status
```

> **Si NO hay Terminal/SSH:** sube `vendor.zip` y extráelo; importa la base
> con phpMyAdmin (exporta tu MySQL local ya migrado); y crea el admin
> insertando la fila manualmente o ejecutando los comandos vía un script
> temporal. El método con Terminal es muy preferible.

### Tras cada actualización futura
```bash
php artisan migrate --force
php artisan config:cache && php artisan route:cache && php artisan view:cache
php artisan filament:assets
```

---

## 4. Checklist de despliegue Laravel

### Preparación
- [ ] Activar **PHP 8.2/8.3** en cPanel (MultiPHP Manager) para el subdominio
- [ ] Habilitar extensiones: **gd, intl, zip**, mbstring, openssl, pdo_mysql,
      curl, fileinfo, tokenizer, xml, bcmath, ctype
- [ ] `config/cors.php` con `https://integridaddemocratica.com.pe`

### Base de datos
- [ ] Crear base MySQL + usuario + ALL PRIVILEGES (cPanel → MySQL Databases)
- [ ] Anotar nombre/usuario/contraseña (con prefijo de cuenta)

### Subida de archivos
- [ ] Subir el proyecto a `~/laravel_api/` (fuera de public_html)
- [ ] Subir `vendor/` o ejecutar `composer install --no-dev`
- [ ] Crear subdominio `api.*` con docroot → `laravel_api/public`
- [ ] Copiar `.env.production` → `.env` y completar valores

### Configuración (.env)
- [ ] `APP_ENV=production`, `APP_DEBUG=false`
- [ ] `APP_URL=https://api.integridaddemocratica.com.pe`
- [ ] `DB_CONNECTION=mysql` + credenciales reales
- [ ] `CLOUDINARY_CLOUD_NAME=dnzq3zzau` + KEY + SECRET
- [ ] Datos SMTP del correo (cPanel → Email Accounts)
- [ ] `ADMIN_PASSWORD` fuerte

### Comandos
- [ ] `php artisan key:generate`
- [ ] `php artisan migrate --force`
- [ ] `php artisan db:seed --class=...\\AdminUserSeeder --force`
- [ ] `php artisan storage:link`
- [ ] `php artisan filament:assets`
- [ ] `php artisan config:cache && route:cache && view:cache`

### Permisos
- [ ] `storage/` y `bootstrap/cache/` con permisos **775** (escribibles)

### Verificación final
- [ ] `https://api.integridaddemocratica.com.pe/up` → 200 (health check)
- [ ] `.../api/products` → JSON con productos
- [ ] `.../api/categories` → JSON
- [ ] `.../admin` → login de Filament; entra con el admin creado
- [ ] Subir una imagen de producto en /admin → llega a Cloudinary
- [ ] El frontend (integridaddemocratica.com.pe) carga el catálogo sin error CORS
- [ ] Crear un pedido desde el frontend → llega el correo de confirmación

---

## 5. Errores frecuentes en cPanel y solución

| Error / síntoma | Causa | Solución |
|---|---|---|
| **500** al abrir el API | falta `APP_KEY` o `.env` mal | `php artisan key:generate`; revisar credenciales; ver `storage/logs/laravel.log` |
| **403 / Forbidden** o página en blanco | docroot mal apuntado | Docroot del subdominio debe ser `laravel_api/public`, no la raíz |
| Catálogo del frontend **vacío** | CORS | Añadir dominio a `config/cors.php` y `php artisan config:cache` |
| `SQLSTATE[HY000] [2002]` | DB host/credenciales | `DB_HOST=127.0.0.1`, usuario con ALL PRIVILEGES |
| `could not find driver` | `pdo_mysql` desactivado | Activar extensión en *Select PHP Version* |
| `Class "...Intl..." not found` / fechas | falta `ext-intl` | Activar `intl` |
| Error al **exportar Excel** de pedidos | falta `ext-gd`/`ext-zip` | Activar `gd` y `zip` |
| `/admin` sin estilos | assets Filament no publicados | `php artisan filament:assets` |
| `storage:link` falla / "symlink() disabled" | symlinks deshabilitados | Crear el symlink desde *File Manager*, o copiar `storage/app/public` a `public/storage`. (Las imágenes usan Cloudinary, impacto menor) |
| Subida de imágenes falla en /admin | credenciales Cloudinary | Revisar `CLOUDINARY_KEY/SECRET/CLOUD_NAME` |
| `419 Page Expired` en /admin | sesión/cookie | `SESSION_DRIVER=database` + tabla `sessions` migrada; `SESSION_SECURE_COOKIE=true` con HTTPS |
| Composer agota memoria | límite PHP CLI | `php -d memory_limit=-1 composer install --no-dev`, o subir `vendor/` ya generado |
| Cambios en `.env` no aplican | config cacheada | `php artisan config:clear` y luego `config:cache` |
| `php artisan serve` no sirve el sitio | Procfile de Railway | Ignorar; en cPanel sirve Apache vía `public/`, no `artisan serve` |
| Correo de pedido no llega | SMTP mal | Usar SMTP de cPanel (puerto 465 `smtps`); el envío es **síncrono**, no hay cola |

---

## 6. Notas sobre dependencias en hosting compartido

- **`php artisan serve` (Procfile / nixpacks.toml):** son de Railway. En cPanel
  **no se usan**; el sitio lo sirve Apache desde `public/`. Puedes dejar esos
  archivos, no estorban.
- **Colas y cron:** ningún Mailable/Notification implementa `ShouldQueue` y no
  hay scheduler → **no configures worker ni cron job**. `QUEUE_CONNECTION=database`
  queda inerte.
- **`vendor/` ya incluido** (+ `vendor.zip`): útil si el hosting no tiene
  Composer. Aun así, lo ideal es `composer install --no-dev` en el servidor.
- **Filament 5.6:** sus assets (`css/`, `js/`, `fonts/`) ya están en `public/`;
  re-publícalos con `filament:assets` tras subir por seguridad.
- **Extensiones obligatorias:** `gd`, `intl`, `zip` (por Excel y Filament/Laravel),
  además de las estándar de Laravel.
- **`exec`/`proc_open` deshabilitados:** habitual en shared hosting y **no afecta**
  a esta app (no se usan en producción).
