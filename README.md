# Protección de cargas

Protección de cargas para Nextcloud 34: conserva el archivo anterior cuando una carga es rechazada y verifica una ubicación temporal segura.

[![Estado de CI](https://github.com/APS-Conecta/files-upload-guard/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/APS-Conecta/files-upload-guard/actions/workflows/ci.yml)
[![Última versión](https://img.shields.io/github/v/release/APS-Conecta/files-upload-guard)](https://github.com/APS-Conecta/files-upload-guard/releases/latest)
[![Licencia AGPL-3.0-or-later](https://img.shields.io/badge/licencia-AGPL--3.0--or--later-blue)](LICENSE)

## Qué hace

- Permite que Nextcloud prepare una carga WebDAV en un archivo temporal de la carpeta de destino (`<identificador>.ocTransferId<número>.part`) cuando esa carpeta admite la creación, en lugar de escribir directamente sobre el archivo anterior.
- Rechaza la carga con el mensaje «No se pudo preparar la carga. Contacta a la administración.» cuando la carpeta no admite la creación del archivo temporal o cuando ese archivo ya existe.
- Envuelve el almacenamiento solo en las solicitudes PUT y MOVE. En una carga por fragmentos, los PUT de los fragmentos (en `/dav/uploads/<usuario>/<carga>/<fragmento>`) siguen la preparación de Nextcloud, y el MOVE que ensambla el archivo completo mantiene la protección.
- En una solicitud WebDAV autenticada, antes de que DAV resuelva la ruta, lista la carpeta del usuario con la interfaz nativa de archivos cuando falta la carpeta de primer nivel de la ruta o del destino de un MOVE; ese listado crea las carpetas superiores de las carpetas de equipo anidadas.
- Deja a Nextcloud las demás comprobaciones de permisos: la creación en carpetas y archivos comunes, y el permiso de actualización del archivo de destino.

## Estructura

```text
.github/      flujos de CI y de publicación de versiones
appinfo/      manifiesto de la aplicación (info.xml)
docs/         guías para agentes (docs/agents/), en inglés, generadas desde APS-Conecta/.github
lib/          servidor en PHP: registro de los listeners, preparación de las carpetas superiores y envoltorio de almacenamiento
tests/        comprobaciones del envoltorio de almacenamiento contra Nextcloud 34
NOVEDADES.md  novedades de cada versión, en español
```

## Requisitos

- Nextcloud 34 y PHP 8.2 o posterior; los declara `appinfo/info.xml`.
- Para instalar a mano: `curl`, `signify-openbsd` (en otras distribuciones, `signify`), `sha256sum` y `tar`.
- Para desarrollar: Git y Docker. Las comprobaciones corren en la imagen de Nextcloud 34.0.5 que fija `.github/workflows/ci.yml`.

## Instalación

**En la suite:** [gestion-aio](https://github.com/APS-Conecta/gestion-aio) instala Protección de cargas entre sus aplicaciones por defecto, desde la versión firmada más reciente que admite su Nextcloud.

**En un Nextcloud 34 existente**, desde la última versión firmada:

```bash
base=https://github.com/APS-Conecta/files-upload-guard/releases/latest/download
curl -fsSL -O "$base/files_upload_guard.tar.gz" -O "$base/info.xml" -O "$base/SHA256SUMS" -O "$base/SHA256SUMS.minisig"
curl -fsSL -O https://raw.githubusercontent.com/APS-Conecta/gestion-aio/main/aps/provisionador/apps.pub
signify-openbsd -V -p apps.pub -m SHA256SUMS -x SHA256SUMS.minisig
sha256sum -c SHA256SUMS
nc=/var/www/nextcloud    # la carpeta de Nextcloud
sudo tar -xzf files_upload_guard.tar.gz -C "$nc/apps"
sudo chown -R www-data:www-data "$nc/apps/files_upload_guard"
sudo -u www-data php "$nc/occ" app:enable files_upload_guard
```

## Inicio rápido de desarrollo

1. Clona el repositorio: `git clone https://github.com/APS-Conecta/files-upload-guard.git`.
2. Entra en el clon: `cd files-upload-guard`.
3. Lee la imagen de Nextcloud 34.0.5 que fija CI: `img=$(grep -o 'ghcr.io/aps-conecta/aio-nextcloud@sha256:[0-9a-f]*' .github/workflows/ci.yml)`.
4. Comprueba la sintaxis de PHP y ejecuta las comprobaciones del envoltorio de almacenamiento en esa imagen, sin red: `docker run --rm --network none --read-only --tmpfs /tmp --entrypoint bash --env NEXTCLOUD_ROOT=/usr/src/nextcloud --volume "$PWD:/app:ro" --workdir /app "$img" -euo pipefail -c 'find lib tests -name "*.php" -print0 | xargs -0 -n 1 php -l; php tests/staging.php'`.

## Publicación de versiones

1. Fija la versión nueva, por ejemplo `0.1.3`, en `appinfo/info.xml`: `sed -i 's|<version>[^<]*</version>|<version>0.1.3</version>|' appinfo/info.xml`.
2. Escribe en `NOVEDADES.md` la sección `## 0.1.3 - AAAA-MM-DD` con lo que nota una persona (sin ella, `release.yml` falla), y fusiona el cambio en `main` por pull request.
3. Crea y sube la etiqueta:

   ```bash
   git tag v0.1.3
   git push origin v0.1.3
   ```

4. Espera el flujo compartido que llama `.github/workflows/release.yml`: comprueba que la etiqueta sea `v` más la versión de `info.xml`, firma `SHA256SUMS` en el entorno `release` y publica `files_upload_guard.tar.gz`, `info.xml`, `SHA256SUMS` y `SHA256SUMS.minisig`.

## Documentación

- [Referencia para desarrollo](https://aps-conecta.github.io/documentation/desarrollo/files-upload-guard.html): el registro de eventos, el primer acceso, la preparación temporal, la publicación y las pruebas.
- [Novedades](https://aps-conecta.github.io/documentation/proyecto/novedades/files-upload-guard.html): los cambios de cada versión.
- [AIO](https://aps-conecta.github.io/documentation/administracion/aio.html): la protección de cargas y el antivirus de archivos en la administración de la suite.
- [Archivos](https://aps-conecta.github.io/documentation/usuario/archivos/index.html): cómo cargar archivos y qué ocurre cuando se rechaza una sustitución.

## Licencia

AGPL-3.0-or-later ([`LICENSE`](LICENSE)); los avisos de la organización están en el [aviso legal](https://aps-conecta.github.io/documentation/aviso.html).
