# Cuaderno AULES

La versión actual es **0.4.6**. Cuaderno AULES es una aplicación no oficial, de instalación local o autohospedada, para consultar tus cursos de AULES y trabajar con notas por RA y CE, rúbricas y la programación de aula.

Esta versión mejora la recuperación de parciales borrados o interrumpidos en AULES y detalla los errores de lectura o de comprobación de las notas del borrador. El parcial nuevo permanece oculto hasta que se comprueban las notas.

Hay dos formas de instalarlo:

| Equipo | Cómo se instala |
| --- | --- |
| Mac con chip de Apple (M1 o posterior) | [App de escritorio](#mac-app-de-escritorio) o [Docker](#windows-linux-y-mac-si-lo-prefieres-docker) |
| Mac con procesador Intel | [Docker](#windows-linux-y-mac-si-lo-prefieres-docker) |
| Windows 10 y 11 | [Docker](#windows-linux-y-mac-si-lo-prefieres-docker) |
| Linux | [Docker](#windows-linux-y-mac-si-lo-prefieres-docker) |

¿No sabes qué Mac tienes? Menú Apple > Acerca de este Mac. Si pone "Chip Apple M1" (o M2, M3...), es chip de Apple; si pone "Procesador Intel", usa Docker.

## Mac: app de escritorio

1. **[Descarga la app para Mac](https://github.com/sotoliborio/aules-cuaderno-releases/releases/download/v0.4.6/Cuaderno-AULES-0.4.6-Mac.dmg)**, abre el `.dmg` y arrastra **Cuaderno AULES** a Aplicaciones.
2. Abre **Cuaderno AULES** desde Aplicaciones. El instalador tiene firma local, no está notarizado por Apple y macOS puede mostrar un aviso. Descárgalo solo de esta página y verifica el archivo con `SHA256SUMS.txt` antes de abrirlo.
3. Si macOS bloquea el primer intento, y solo si has comprobado la descarga, consulta la guía de Apple para [permitir esta app concreta en Privacidad y seguridad](https://support.apple.com/es-es/102445). No desactives la protección de todo el Mac. Si el equipo del centro no permite la excepción, usa Docker.
4. Si ya tenías el Cuaderno, cierra la app y guarda una copia del registro antes de sustituirla. Puedes instalar esta versión manualmente desde el DMG sin mover tus datos. La 0.4.6 no se ofrece en el actualizador integrado.

## Windows, Linux y Mac (si lo prefieres): Docker

El cuaderno funciona dentro de Docker y se usa desde el navegador en `http://localhost:3000`. Solo se puede abrir desde tu propio equipo: nadie de la red puede entrar.

**1. Instala Docker** (una sola vez)

- Windows y Mac: instala [Docker Desktop](https://www.docker.com/products/docker-desktop/) y ábrelo. En Mac, elige la descarga de tu procesador (chip de Apple o Intel). En Windows te pedirá activar WSL 2 y reiniciar; acepta. Si al abrir Docker Desktop dice que falta la virtualización, hay que activarla en la BIOS del equipo (en un equipo del centro, pídeselo a quien lo administra).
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

Se copian cursos, notas, rúbricas, programación de aula e historial, y se comprueba que la copia coincide con el original. La carpeta de la app no se modifica. Si ya había un cuaderno en Docker, se guarda aparte, no se borra. Después vuelve a conectar AULES en **Ajustes > AULES**.

## Primeros pasos

1. En **Ajustes > AULES**, conecta tu cuenta e importa tus cursos.
2. **La IA es opcional.** El cuaderno funciona entero sin ella. Si quieres usarla (preparar rúbricas, sugerir CE y la programación de aula), ve a **Ajustes > Inteligencia artificial**, pulsa **Descargar Codex** o **Descargar Claude** (unos 160 o 175 MB, una sola vez) y conecta **tu propia cuenta**. Se aplica la cuota de tu cuenta.
   - Codex necesita activar "Inicio de sesión con código de dispositivo" en [Seguridad de ChatGPT](https://chatgpt.com/#settings/Security).

## Privacidad y uso autorizado

Cuaderno AULES es una aplicación independiente, no oficial de la Generalitat Valenciana. Se instala en el equipo del docente o se ejecuta en su propio contenedor Docker. Este repositorio distribuye el instalador y la imagen: no es un servicio que aloje cuadernos, cursos ni calificaciones de terceros.

**Trabajar desde casa no convierte las notas y demás datos del alumnado en datos de uso personal.** Antes de importar datos reales, comprueba que la Administración educativa o el centro responsable ha autorizado la herramienta, el equipo y las funciones que vas a usar. Si no está autorizado o tienes dudas, usa datos ficticios y consulta al delegado de protección de datos. El permiso para entrar en AULES no sustituye esa autorización.

- **AULES.** La app conecta con AULES desde tu instalación mediante tu cuenta y las sesiones o tokens que correspondan, según los permisos que ya tengas. Puede leer cursos, alumnado, calificaciones y retroalimentación. También puede configurar rúbricas y preparar o publicar un parcial por RA si lo solicitas. Revisa el curso, el contenido y la visibilidad antes de confirmar cualquier escritura. Hay funciones que requieren una sesión web temporal además de la API.
- **Datos del cuaderno.** La base de datos, los documentos y las copias se conservan en tu instalación. En Mac, se guardan en la carpeta de la aplicación; en Docker, principalmente en el volumen persistente. El contenedor oficial publica el puerto solo en el propio equipo. No expongas el puerto ni compartas el volumen, el perfil, las copias o las exportaciones.
- **Acceso a AULES.** En el paquete de escritorio, si eliges recordar el acceso, se guardan datos de sesión en el Llavero de macOS; en el contenedor estándar, la sesión de AULES se mantiene en memoria. Cerrar la sesión local no revoca los tokens en AULES. Las copias de versiones anteriores pueden conservar datos de sesión antiguos; trata esas copias como sensibles.
- **IA opcional.** Con una función de IA activada por ti, el contenido necesario se envía al proveedor que eliges (OpenAI o Anthropic) con tu propia cuenta. Según la función puede incluir el enunciado, tus indicaciones, criterios y contenido o imágenes extraídos de adjuntos del enunciado y archivos de referencia que hayas añadido. Si eliges ayuda de IA para la programación de aula, puede enviarse el texto necesario para prepararla. Si esos textos o archivos contienen nombres, notas u otros datos personales, no presupongas que se eliminan. No los incluyas y no uses la IA con datos reales sin autorización específica. Las funciones de IA no necesitan tus credenciales de AULES.
- **Soporte, exportaciones y copias.** No publiques ni envíes por GitHub contraseñas, tokens, notas, nombres, entregas, pantallazos, archivos de base de datos ni registros que permitan identificar al alumnado. Para comunicar un fallo, reproduce con datos ficticios o redacta antes la información sensible.

Referencia: [Guía de la AEPD para el ámbito educativo](https://www.aepd.es/guias/guia-proteccion-datos-ambito-educativo.pdf).

## Si algo falla

- App de Mac: ciérrala y vuelve a abrirla; solo puede haber una copia abierta.
- Docker: comprueba que Docker Desktop está abierto y ejecuta `docker compose ps` en la carpeta del cuaderno. `docker compose logs` muestra los mensajes del cuaderno.
- Conserva el mensaje que aparezca y compártelo sin contraseñas ni datos del alumnado.
- `SHA256SUMS.txt` permite comprobar las descargas.

El desarrollo se mantiene en un repositorio privado. Este repositorio solo publica las descargas.
