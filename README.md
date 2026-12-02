# Cuaderno AULES

La versión actual es **0.4.0**. Cuaderno AULES reúne tus cursos de AULES, las notas por RA y CE, las rúbricas y la programación de aula.

| Equipo | Cómo se instala |
| --- | --- |
| Mac con chip de Apple (M1 o posterior) | [App de escritorio](#mac-app-de-escritorio) o [Docker](#docker-windows-linux-y-mac) |
| Mac con procesador Intel | [Docker](#docker-windows-linux-y-mac) |
| Windows 10 u 11 (64 bits) | [Docker](#docker-windows-linux-y-mac) |
| Linux | [Docker](#docker-windows-linux-y-mac) |

¿No sabes qué Mac tienes? Menú Apple > Acerca de este Mac. Si pone "Chip Apple M1" (o M2, M3...), es chip de Apple; si pone "Procesador Intel", usa Docker.

## Mac: app de escritorio

1. **[Descarga la app para Mac](https://github.com/sotoliborio/aules-cuaderno-releases/releases/download/v0.4.0/Cuaderno-AULES-0.4.0-Mac.dmg)**, abre el `.dmg` y arrastra **Cuaderno AULES** a Aplicaciones.
2. Antes de abrirla por primera vez, abre la app Terminal, pega esta línea y pulsa Intro:

   ```
   xattr -dr com.apple.quarantine "/Applications/Cuaderno AULES.app"
   ```

   La app no está firmada con una cuenta de desarrollador de Apple. Sin este paso, macOS puede bloquearla o decir que está dañada. El comando solo quita la marca que pone el navegador a los archivos descargados. Hazlo únicamente con el `.dmg` de esta página. Solo hace falta una vez.
3. Para actualizar: **Ajustes > General > Buscar actualizaciones**. Antes de instalar se guarda una copia de tu cuaderno.

## Docker: Windows, Linux y Mac

El cuaderno funciona dentro de Docker y se usa desde el navegador en `http://localhost:3000`. Solo se puede abrir desde tu propio equipo: nadie de la red puede entrar.

### 1. Instala Docker (una sola vez)

- **Windows:** instala [Docker Desktop](https://www.docker.com/products/docker-desktop/) y ábrelo. Te pedirá activar WSL 2 y reiniciar; acepta. Si al abrirlo dice que falta la virtualización, hay que activarla en la BIOS del equipo (en un equipo del centro, pídeselo a quien lo administra).
- **Mac:** instala [Docker Desktop](https://www.docker.com/products/docker-desktop/) eligiendo la versión de tu Mac (chip de Apple o Intel) y ábrelo.
- **Linux:** instala Docker Engine con el plugin `docker compose` siguiendo la [guía oficial](https://docs.docker.com/engine/install/). Si `docker` te da un error de permisos, antepón `sudo` a los comandos de esta página.

Antes de seguir, comprueba que Docker Desktop está abierto y dice que está en marcha.

### 2. Instala el cuaderno

1. Crea una carpeta, por ejemplo `Cuaderno AULES` en Documentos.
2. Abre una terminal en esa carpeta:
   - Windows 11: en el Explorador, clic derecho dentro de la carpeta > **Abrir en Terminal**.
   - Windows 10: dentro de la carpeta, mantén Mayúsculas, clic derecho > **Abrir la ventana de PowerShell aquí**.
   - Mac: en el Finder, clic derecho sobre la carpeta > Servicios > **Nuevo terminal en la carpeta**.
   - Linux: abre una terminal y entra en la carpeta con `cd`.
3. Descarga el archivo de instalación y arranca el cuaderno:

   Windows (PowerShell):

   ```
   curl.exe -LO https://github.com/sotoliborio/aules-cuaderno-releases/releases/latest/download/docker-compose.yml
   docker compose up -d
   ```

   Mac y Linux:

   ```
   curl -LO https://github.com/sotoliborio/aules-cuaderno-releases/releases/latest/download/docker-compose.yml
   docker compose up -d
   ```

   Si lo prefieres, también puedes [descargar docker-compose.yml](https://github.com/sotoliborio/aules-cuaderno-releases/releases/latest/download/docker-compose.yml) desde el navegador y moverlo a la carpeta. Tiene que llamarse exactamente `docker-compose.yml`.

4. Abre **http://localhost:3000** en el navegador. La primera vez tarda un poco porque se descarga el cuaderno.

El cuaderno arranca solo cada vez que abres Docker Desktop (en Linux, al encender el equipo). Si un día no carga, abre Docker Desktop y espera a que diga que está en marcha.

### Actualizar

Cuando haya versión nueva lo verás en **Ajustes > General**. En la carpeta del cuaderno ejecuta:

```
docker compose pull
docker compose up -d
```

Tus datos están en un volumen de Docker (`cuaderno-aules_cuaderno-aules-datos`) y no se tocan al actualizar.

### Pasar tus datos desde la app de escritorio

Si usabas la app de escritorio, puedes llevarte el cuaderno a Docker sin abrir la app. En la carpeta del `docker-compose.yml`:

- Windows (PowerShell):

  ```
  docker compose stop
  docker compose run --rm -v "$env:APPDATA\es.aules.cuaderno.escritorio\.data:/import:ro" cuaderno python outputs/aules-evaluacion/desktop_to_docker.py
  docker compose up -d
  ```

- Mac:

  ```
  docker compose stop
  docker compose run --rm -v "$HOME/Library/Application Support/es.aules.cuaderno.escritorio/.data:/import:ro" cuaderno python outputs/aules-evaluacion/desktop_to_docker.py
  docker compose up -d
  ```

Se copian cursos, notas, rúbricas, programación de aula e historial, y se comprueba que la copia coincide con el original. La carpeta de la app no se modifica. Si ya había un cuaderno en Docker, se guarda aparte, no se borra. Después vuelve a conectar AULES en **Ajustes > AULES**.

### Desinstalar

En la carpeta del cuaderno, `docker compose down` lo detiene y lo quita, pero conserva tus datos. Para borrar también los datos: `docker compose down -v` (no se puede deshacer).

## Primeros pasos

1. En **Ajustes > AULES**, conecta tu cuenta e importa tus cursos.
2. **La IA es opcional.** El cuaderno funciona entero sin ella. Si quieres usarla (preparar rúbricas, sugerir CE y la programación de aula), ve a **Ajustes > Inteligencia artificial**, pulsa **Descargar Codex** o **Descargar Claude** (unos 160 o 175 MB, una sola vez) y conecta **tu propia cuenta**. Se aplica la cuota de tu cuenta.
   - Codex necesita activar "Inicio de sesión con código de dispositivo" en [Seguridad de ChatGPT](https://chatgpt.com/#settings/Security).

## Tus datos

- El cuaderno empieza vacío. No incluye alumnado, cursos, entregas, contraseñas ni sesiones de nadie.
- Todo se guarda en tu equipo: en la app de Mac, en `~/Library/Application Support/es.aules.cuaderno.escritorio`; en Docker, en su volumen.
- Tu contraseña de AULES no se guarda en ningún archivo. Las credenciales y los tokens no se envían a la IA.
- Las funciones de IA envían al proveedor elegido (OpenAI o Anthropic) el enunciado de la tarea y tus indicaciones, nunca las entregas del alumnado. Las propuestas son borradores que revisas tú.
- En AULES, el cuaderno solo configura rúbricas y el parcial por RA, siempre a petición tuya. Las notas de las tareas las pones tú en AULES y el cuaderno las lee al actualizar.

## Si algo falla

- App de Mac: ciérrala y vuelve a abrirla; solo puede haber una copia abierta.
- Docker: comprueba que Docker Desktop está abierto y ejecuta `docker compose ps` en la carpeta del cuaderno. `docker compose logs` muestra los mensajes del cuaderno.
- Si el puerto 3000 ya lo usa otro programa, crea junto al `docker-compose.yml` un archivo `.env` con la línea `CUADERNO_PORT=3001`, ejecuta `docker compose up -d` y abre `http://localhost:3001`.
- Conserva el mensaje que aparezca y compártelo sin contraseñas ni datos del alumnado.
- `SHA256SUMS.txt` (en la [página de la versión](https://github.com/sotoliborio/aules-cuaderno-releases/releases/latest)) permite comprobar las descargas.

El desarrollo se mantiene en un repositorio privado. Este repositorio solo publica las descargas.
