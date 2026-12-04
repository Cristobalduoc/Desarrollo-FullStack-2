# Desarrollo-FullStack-2
GUÍA PARA EJECUTAR FACTORY.IO EN WINDOWS
Frontend, backend, MySQL y Swagger

Esta guía sirve para ejecutar el proyecto en el computador de presentación o en otro PC. Abre tres terminales: una para el backend, otra para el frontend y, si quieres, una tercera para comprobar Swagger.

============================================================
1. QUÉ DEBES TENER INSTALADO EN EL OTRO PC
============================================================

1) Java JDK 17 o superior.
   Comprueba en PowerShell:
       java -version

2) Node.js y npm.
   Comprueba:
       node --version
       npm --version

3) MySQL Server iniciado y escuchando en el puerto 3306.
   MySQL Workbench sirve para administrar la base de datos, pero por sí solo no reemplaza al servidor MySQL.

4) Conexión a Internet la primera vez para descargar dependencias de Maven y npm. Las imágenes de productos vienen dentro de la carpeta pública del frontend y no necesitan Internet al ejecutarse.

No es obligatorio instalar Maven globalmente: el backend incluye el Maven Wrapper mvnw.cmd.

============================================================
2. COPIAR EL PROYECTO AL OTRO PC
============================================================

Copia las dos carpetas completas:

    ecom_app_back-main
    ecom_app_front-master

Puedes omitir las carpetas generadas node_modules, build y target para reducir el tamaño. Se volverán a generar al instalar dependencias o compilar.

No omitas estos archivos:
- Backend: pom.xml, mvnw.cmd, carpeta .mvn y carpeta src.
- Frontend: package.json, package-lock.json, carpeta public y carpeta src.
- Dentro de public, conserva también images\products, donde están las imágenes del catálogo.

Los archivos de código no contienen las contraseñas de MySQL ni la clave JWT. Esos valores se configuran localmente en el PC donde se ejecuta el backend.

============================================================
3. PREPARAR MYSQL
============================================================

1) Inicia MySQL Server.
2) La aplicación espera el servidor en localhost:3306.
3) La configuración actual utiliza el usuario MySQL root y toma su contraseña de SPRING_DATASOURCE_PASSWORD.
4) La base de datos se llama ecommerce_db. La configuración permite crearla automáticamente y Hibernate crea o actualiza las tablas al iniciar.

IMPORTANTE SOBRE LOS DATOS:
- Al iniciar, el backend agrega los productos de demostración que falten, en 6 categorías. No borra ni reemplaza los productos existentes.
- En el catálogo antiguo, los productos llamados "GPU Factory", "Procesador Factory" y "Monitor Factory" conservan su información y reciben una imagen local ilustrativa.
- Las imágenes ilustrativas vienen guardadas en ecom_app_front-master\public\images\products; el frontend las sirve desde /images/products/ y no necesita Internet para mostrarlas.
- El bootstrap crea las cuentas iniciales que falten.
- Para conservar productos, categorías y pedidos de otro PC, exporta la base ecommerce_db desde MySQL Workbench y luego impórtala en el nuevo PC.
- No compartas la contraseña de MySQL ni incluyas datos sensibles en el ZIP.

============================================================
4. INICIAR EL BACKEND
============================================================

Abre una ventana de PowerShell y ejecuta:

    cd "C:\ruta\donde\copiaste\ecom_app_back-main"

Antes del primer inicio con una base vacía, configura las contraseñas y la clave JWT en ESA MISMA ventana de PowerShell. Los valores se solicitan ocultos y no quedan escritos en el archivo del proyecto:

    $secure = Read-Host "Contraseña del usuario MySQL root" -AsSecureString
    $env:SPRING_DATASOURCE_PASSWORD = (New-Object System.Net.NetworkCredential -ArgumentList '', $secure).Password

    $secure = Read-Host "Clave JWT (mínimo 32 caracteres)" -AsSecureString
    $env:FACTORY_JWT_SECRET = (New-Object System.Net.NetworkCredential -ArgumentList '', $secure).Password

    $secure = Read-Host "Contraseña inicial de ADMIN (mínimo 12 caracteres)" -AsSecureString
    $env:FACTORY_ADMIN_PASSWORD = (New-Object System.Net.NetworkCredential -ArgumentList '', $secure).Password

    $secure = Read-Host "Contraseña inicial de VENDEDOR (mínimo 12 caracteres)" -AsSecureString
    $env:FACTORY_VENDEDOR_PASSWORD = (New-Object System.Net.NetworkCredential -ArgumentList '', $secure).Password

    $secure = Read-Host "Contraseña inicial de CLIENTE (mínimo 12 caracteres)" -AsSecureString
    $env:FACTORY_CLIENTE_PASSWORD = (New-Object System.Net.NetworkCredential -ArgumentList '', $secure).Password

Define las variables FACTORY_*_PASSWORD si la base está vacía y el bootstrap debe crear esas cuentas. Los nombres de usuario predeterminados son admin, vendedor y cliente. Las contraseñas deben ser distintas y tener al menos 12 caracteres.

Si la base ya contiene esas cuentas, el bootstrap no cambia sus contraseñas. Para una base existente, configura las variables que realmente necesite el entorno.

En desarrollo local por HTTP, `FACTORY_REFRESH_COOKIE_SECURE` puede quedar sin configurar (por defecto `false`) y `FACTORY_REFRESH_COOKIE_SAME_SITE` queda como `Strict`. En producción con HTTPS, configura `FACTORY_REFRESH_COOKIE_SECURE=true`. Si el frontend y el backend quedan en sitios distintos, configura también `FACTORY_REFRESH_COOKIE_SAME_SITE=None`; `None` requiere HTTPS y `Secure`.

Inicia Spring Boot:

    .\mvnw.cmd spring-boot:run

La primera vez puede tardar porque Maven descargará dependencias. Deja esta ventana abierta mientras uses la aplicación. Cuando termine de iniciar, el backend queda escuchando normalmente en el puerto 8080.

============================================================
5. INICIAR EL FRONTEND
============================================================

Abre una SEGUNDA ventana de PowerShell:

    cd "C:\ruta\donde\copiaste\ecom_app_front-master"

Instala dependencias usando el archivo de bloqueo:

    npm.cmd ci

Esto normalmente se hace la primera vez en ese PC, o después de cambiar package-lock.json. Luego inicia React:

    npm.cmd start

El navegador debería abrir:

    http://localhost:3000

Deja la ventana de PowerShell abierta mientras haces la demostración.

============================================================
6. ABRIR SWAGGER
============================================================

Swagger forma parte del backend: no se inicia en una aplicación separada.

Con el backend iniciado, abre:

    http://localhost:8080/swagger-ui/index.html

La especificación OpenAPI está disponible en:

    http://localhost:8080/v3/api-docs

Puedes usar Swagger para revisar las rutas versionadas bajo /api/v1 y probar solicitudes. Algunas operaciones necesitan autenticación; primero inicia sesión para obtener un JWT y autoriza las solicitudes con el esquema Bearer si Swagger lo solicita.

============================================================
7. ORDEN RECOMENDADO PARA LA DEMOSTRACIÓN
============================================================

1) Inicia MySQL Server.
2) Inicia el backend en la primera terminal y espera que termine el arranque; agregará al catálogo los productos de demostración que falten.
3) Abre Swagger y comprueba que carga.
4) Inicia el frontend en la segunda terminal.
5) Abre http://localhost:3000.
6) Inicia sesión con una cuenta de prueba y abre el catálogo para verificar sus productos e imágenes.
7) Recarga la página: si el refresh token sigue vigente, la sesión debe restaurarse automáticamente.
Si tenías una sesión abierta antes de instalar esta actualización, inicia sesión otra vez para que el backend cree la cookie de renovación.

Si quieres conservar los datos de tu computador, exporta e importa ecommerce_db. El catálogo de demostración se completa con los productos que falten y conserva los datos ya existentes.

============================================================
8. QUÉ CAMBIA SI EL PROYECTO SE EJECUTA EN OTRO PC
============================================================

CASO A: TODO SE EJECUTA EN EL MISMO PC

No cambies las URL: el frontend y el backend usan localhost, y MySQL también debe estar en ese PC. Configura las contraseñas y la clave JWT propias de ese computador.

CASO B: EL FRONTEND ESTÁ EN UN PC Y EL BACKEND EN OTRO

La configuración actual del frontend apunta a http://localhost:8080. En un navegador, localhost significa el computador del usuario, no el computador servidor. Debes:

- Cambiar la URL base de los servicios Axios del frontend para usar la IP o nombre de red del PC que ejecuta el backend.
- Permitir ese origen del frontend en CorsConfig.java y SecurityConfig.java.
- Permitir el acceso de red al puerto 8080 y proteger el equipo servidor.
- No publicar MySQL directamente a Internet.

La configuración CORS actual permite http://localhost:3000. Si el puerto o el origen del frontend cambia, CORS debe actualizarse en ambas configuraciones.

CASO C: CAMBIA EL PUERTO 8080 O EL PUERTO 3000

El frontend tiene la URL del backend escrita en sus servicios Axios. Si el backend deja de usar el puerto 8080, actualiza esas URL. Si cambia el puerto/origen del frontend, actualiza CORS en backend.

============================================================
9. PROBLEMAS COMUNES
============================================================

Error de conexión a MySQL:
- Confirma que MySQL Server está iniciado.
- Revisa que escuche en el puerto 3306.
- Confirma SPRING_DATASOURCE_PASSWORD.
- Confirma que el usuario configurado tenga permisos sobre ecommerce_db.

El backend no parte por la clave JWT:
- FACTORY_JWT_SECRET debe estar definida y tener al menos 32 bytes.
- Define la variable en la misma terminal desde la que ejecutas mvnw.cmd.

La sesión no se restaura:
- Confirma que el navegador permita cookies para localhost y que el frontend esté en http://localhost:3000.
- En desarrollo local por HTTP, no actives `FACTORY_REFRESH_COOKIE_SECURE`.
- En producción con HTTPS, configura `FACTORY_REFRESH_COOKIE_SECURE=true`.
- Si frontend y backend están en sitios distintos, configura `FACTORY_REFRESH_COOKIE_SAME_SITE=None` junto con `FACTORY_REFRESH_COOKIE_SECURE=true`; no uses `None` sobre HTTP.

El frontend muestra error de red o CORS:
- Confirma que el backend esté arriba en http://localhost:8080.
- Confirma que el frontend esté en http://localhost:3000.
- Revisa las URL de Axios y el origen permitido en CorsConfig.java y SecurityConfig.java.

La tienda abre, pero el catálogo está vacío:
- Revisa los mensajes de carga del catálogo en la terminal del backend y confirma que `factory.catalog.seed` no esté configurado como `false`.
- También puedes crear categoría y productos como Administrador o importar la base de demostración.

Las imágenes de productos no aparecen:
- Comprueba que la carpeta public\images\products se haya copiado completa junto con el frontend.
- Si administras el producto, edita su ruta o URL de imagen. Cuando la imagen no carga, se muestra una imagen predeterminada.

No se puede entrar con una cuenta:
- En una base nueva, configura la contraseña de bootstrap antes del primer arranque.
- Los nombres predeterminados son admin, vendedor y cliente.
- Si la cuenta ya existe en la base, cambiar la variable de entorno no cambia su contraseña.

Swagger no abre:
- Swagger depende de que el backend haya iniciado correctamente.
- Prueba primero http://localhost:8080/v3/api-docs y revisa la terminal del backend.

Puerto ocupado:
- El proyecto espera MySQL en 3306, backend en 8080 y frontend en 3000.
- Cierra la aplicación que ocupa el puerto o cambia la configuración correspondiente y actualiza las URL relacionadas.

============================================================
10. RECORDATORIOS DE SEGURIDAD Y ALCANCE
============================================================

- No subas contraseñas, FACTORY_JWT_SECRET ni credenciales al repositorio.
- Las variables configuradas con $env: duran solo mientras exista esa sesión de PowerShell. Si cierras la terminal, vuelve a configurarlas.
- El JWT expira a los 30 minutos.
- El access token se mantiene en memoria. El refresh token se guarda como cookie HttpOnly, se rota al renovar la sesión y vence después de 7 días sin renovación.
- Al recargar la página, React consulta `/api/v1/auth/refresh`; si la cookie es válida, el backend entrega un nuevo JWT sin pedir credenciales.
- El logout revoca el refresh token y elimina la cookie. Por defecto usa `SameSite=Strict`; `Secure` queda desactivado para HTTP local.
- En un entorno publicado con HTTPS, configura `FACTORY_REFRESH_COOKIE_SECURE=true` para activar el atributo `Secure`. Si frontend y backend están en sitios distintos, usa además `FACTORY_REFRESH_COOKIE_SAME_SITE=None`.
- El sistema registra pedidos, pero no procesa pagos en línea.
- Haz una prueba completa en el otro PC antes de la presentación: login, catálogo, pedido y cambio de estado.
