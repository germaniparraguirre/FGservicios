# Publicar FG Servicios para pruebas

## Preparar el hosting una sola vez

1. Creá un subdominio con HTTPS en un hosting que admita PHP 8.1 o superior,
   PDO_MySQL, mbstring y MySQL o MariaDB.
2. Desde el panel del hosting, creá una base de datos vacía.
3. Abrí phpMyAdmin, seleccioná esa base e importá el archivo schema.sql
   del proyecto original. Hacelo una sola vez.
4. Copiá config.example.php con el nombre config.php. Completá db_host,
   db_name, db_user y db_pass con los datos MySQL que figuran en el panel.
5. Subí config.php directamente a la carpeta web del subdominio. En
   InfinityFree normalmente es htdocs. Ahí también quedará index.php
   después del primer despliegue.

## Conectar el repositorio con el hosting

1. En GitHub, abrí el repositorio y entrá en
   Settings → Secrets and variables → Actions.
2. En Secrets, usá New repository secret para crear estas tres entradas:
   - FTP_HOST: servidor FTP del panel, sin protocolo ni ruta.
   - FTP_USER: usuario FTP del hosting.
   - FTP_PASSWORD: contraseña FTP del hosting.
3. Si la carpeta web del subdominio es distinta de htdocs, entrá en
   Variables y creá FTP_DIR con la ruta que corresponda desde la raíz FTP.
4. El flujo se ejecuta al hacer push a main. Si tu rama tiene otro nombre,
   reemplazá main en publicar.yml por el nombre de tu rama.
5. El flujo admite index.php en la raíz del repositorio o dentro de
   fg_servicios_app/. En ambos casos, assets/ y .htaccess deben estar
   junto a index.php.

## Publicar y probar

1. Hacé commit de los archivos y push a tu rama de despliegue.
2. En la pestaña Actions del repositorio, abrí “Publicar FG en hosting PHP”
   y verificá que termine correctamente.
3. Abrí https://TU-SUBDOMINIO/index.php y creá la cuenta administradora
   antes de compartir la dirección con el cliente.
4. Cerrá sesión, volvé a ingresar, cargá un cliente de prueba y guardá
   un presupuesto.

## Actualizaciones

Cada push a la rama configurada vuelve a subir .htaccess, assets/style.css
e index.php. Si más adelante agregás imágenes, scripts u otros archivos
públicos, incorporalos a la lista de publicar.yml.

La base se conserva entre despliegues. Si aparece “Falta config.php”,
verificá que ese archivo esté junto a index.php en el hosting. Si aparece
“No se pudo conectar a MySQL”, revisá los datos MySQL de config.php.
