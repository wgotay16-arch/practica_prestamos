# Guía de instalación en Windows con Docker y Odoo 20.0

## Requisitos
- Odoo 20.0 y PostgreSQL funcionando con Docker Compose.
- El contenedor de Odoo debe montar la carpeta `C:\odoo20\addons` en `/mnt/extra-addons`.
- Base de datos de trabajo: `odoo2026` (si sigue utilizando la base que ya tenía).

## Instalar el proyecto completo
1. Descomprima `practica_prestamos_completa.zip`.
2. Abra PowerShell en la carpeta descomprimida (donde está este documento).
3. Copie la carpeta del módulo en la carpeta de complementos de su Odoo:

```powershell
Copy-Item -Path .\prestamo_unicah -Destination C:\odoo20\addons -Recurse -Force
```

4. Desde PowerShell, inicie o revise los contenedores:

```powershell
cd C:\odoo20
docker compose up -d
docker compose ps
```

5. Para **instalación inicial**, ejecute este comando en `C:\odoo20`:

```powershell
docker compose exec odoo odoo -d odoo2026 -i prestamo_unicah --stop-after-init --db_host=db --db_user=odoo --db_password=TU_CLAVE_DB
```

**Importante:** el comando directo anterior necesita la contraseña PostgreSQL de su propio archivo `docker-compose.yml`. Como opción más sencilla, instale el módulo desde la interfaz de Odoo:
- Entre a http://localhost:8069.
- Active el modo desarrollador y entre a **Aplicaciones**.
- Actualice la lista de aplicaciones.
- Busque **Préstamo de equipo UNICAH** y pulse **Activar**.

6. Si modifica los archivos XML o Python y desea actualizar el módulo, desde la interfaz pulse **Actualizar**. Si usa comandos de consola, utilice `-u prestamo_unicah` y reinicie el contenedor luego de actualizar.

## Una alternativa fiel a la estructura pedida por el docente
La guía original pide `practica_prestamos/prestamo_unicah` como ruta de complementos. Si desea usar exactamente esa estructura dentro de su proyecto Docker, puede cambiar el volumen `./addons:/mnt/extra-addons` por `./practica_prestamos:/mnt/extra-addons` en `docker-compose.yml`, **pero esto deja de montar los módulos que ya tenía dentro de `./addons`**. Para no afectar sus otros módulos, es mejor copiar `prestamo_unicah` a `C:\odoo20\addons` como se indicó arriba.

## Subir el repositorio a GitHub
El proyecto completo conserva sus commits en `.git` (incluye el commit inicial, seis pasos y cuatro retos).
1. Cree en GitHub un repositorio público **vacío** llamado `practica_prestamos` (sin README, .gitignore o licencia inicial de GitHub).
2. Abra PowerShell en la carpeta `practica_prestamos` descomprimida y ejecute:

```powershell
git remote add origin https://github.com/SU_USUARIO/practica_prestamos.git
git branch -M main
git push -u origin main
```

Sustituya `SU_USUARIO` por su usuario real. Si hay un `origin` previo, use `git remote set-url origin URL` en lugar de `git remote add origin`.

## Observaciones
- No se han tomado capturas reales del Odoo del alumno ni se han realizado pruebas funcionales en su base de datos.
- El código se revisó estructuralmente, pero **debe instalarse y probarse dentro de Odoo** antes de entregar.
- Las credenciales de PostgreSQL son suyas y no se incluyen en este proyecto.
