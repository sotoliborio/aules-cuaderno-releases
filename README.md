# Cuaderno AULES

La versión actual es **0.4.6**. Cuaderno AULES reúne tus cursos de AULES, las notas por RA y CE, las rúbricas y la programación de aula.

Esta versión mejora la recuperación de parciales borrados o interrumpidos en AULES y detalla los errores de lectura o de comprobación de las notas del borrador. El parcial nuevo permanece oculto hasta que se comprueban las notas.

Hay dos formas de instalarlo:

| Equipo | Cómo se instala |
| --- | --- |
| Mac con chip de Apple (M1 o posterior) | App de escritorio o Docker |
| Windows 10 y 11 | Docker |
| Linux | Docker |

## Mac: app de escritorio

1. **[Descarga la app para Mac](https://github.com/sotoliborio/aules-cuaderno-releases/releases/download/v0.4.6/Cuaderno-AULES-0.4.6-Mac.dmg)**, abre el `.dmg` y arrastra **Cuaderno AULES** a Aplicaciones.
2. Abre **Cuaderno AULES** desde Aplicaciones. El instalador tiene firma local, no está notarizado por Apple y macOS puede mostrar un aviso. Descárgalo solo de esta página y verifica el archivo con `SHA256SUMS.txt` antes de abrirlo.
3. Si macOS bloquea el primer intento, y solo si has comprobado la descarga, consulta la guía de Apple para [permitir esta app concreta en Privacidad y seguridad](https://support.apple.com/es-es/102445). No desactives la protección de todo el Mac. Si el equipo del centro no permite la excepción, usa Docker.
4. Si ya tenías el Cuaderno, cierra la app y guarda una copia del registro antes de sustituirla. Puedes instalar esta versión manualmente desde el DMG sin mover tus datos. La 0.4.6 no se ofrece en el actualizador integrado.

## Windows, Linux (y Mac si lo prefieres): Docker

El cuaderno funciona dentro de Docker y se usa desde el navegador en `http://localhost:3000`. Solo se puede abrir desde tu propio equipo: nadie de la red puede entrar.

**1. Instala Docker** (una sola vez)

- Windows y Mac: instala [Docker Desktop](https://www.docker.com/products/docker-desktop/) y ábrelo. En Windows te pedirá activar WSL 2 y reiniciar; acepta. Si al abrir Docker Desktop dice que falta la virtualización, hay que activarla en la BIOS del equipo (en un equipo del centro, pídeselo a quien lo administra).
- Linux: instala Docker Engine con el plugin `docker compose` siguiendo la [guía oficial](https://docs.docker.com/engine/install/).

**2. Instala el cuaderno**

1. Crea una carpeta, por ejemplo `Cuaderno AULES` en Documentos.
2. Guarda dentro el archivo **[docker-compose.yml](https://github.com/sotoliborio/aules-cuaderno-releases/releases/download/v0.4.6/docker-compose.yml)** (clic derecho > Guardar enlace como).
3. Abre una terminal en esa carpeta (en Windows, en el Explorador: clic derecho dentro de la carpeta > **Abrir en Terminal**) y ejecuta:

   ```
   docker compose up -d
   ```

4. Abre **http://localhost:3000** en el navegador.

El cuaderno arranca solo cada vez que abres Docker Desktop. Si un día no carga, abre Docker Desktop y espera a que diga que está en marcha.

### Actualizar si ya usas Docker

1. Abre Docker Desktop (en Linux, asegúrate de que Docker está en marcha).
2. Usa la **misma carpeta** en la que guardaste `docker-compose.yml`. Sustituye el archivo por el [docker-compose.yml de la versión actual](https://github.com/sotoliborio/aules-cuaderno-releases/releases/latest/download/docker-compose.yml).
3. Abre la terminal en esa carpeta y ejecuta:

   ```
   docker compose pull
   docker compose up -d
   ```

4. Vuelve a abrir **http://localhost:3000**. Puedes comprobar la versión en **Ajustes > General**.

No necesitas reinstalar Docker ni importar cursos de nuevo. El volumen conserva tus datos. No uses `docker compose down -v`: ese comando sí borra el volumen.

**Pasar tus datos desde la app de escritorio.** Si usabas la app de escritorio, puedes llevarte el cuaderno a Docker sin abrir la app. En la carpeta del `docker-compose.yml`:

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

Se copian cursos, notas, rúbricas, programaciones e historial, y se comprueba que la copia coincide con el original. La carpeta de la app no se modifica. Si ya había un cuaderno en Docker, se guarda aparte, no se borra. Después vuelve a conectar AULES en **Ajustes > AULES**.

## Primeros pasos

1. En **Ajustes > AULES**, conecta tu cuenta e importa tus cursos con su programación.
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
- Conserva el mensaje que aparezca y compártelo sin contraseñas ni datos del alumnado.
- `SHA256SUMS.txt` permite comprobar las descargas.

El desarrollo se mantiene en un repositorio privado. Este repositorio solo publica las descargas.
