<h1 align="center">raycode</h1>

<p align="center">
  Un agente de terminal escrito <b>enteramente en raylang</b>.<br>
  Arranca en <b>5 ms</b>, cabe en un binario de <b>3 MB</b> sin nada alrededor,
  y habla igual con <b>llama.cpp</b> local que con <b>OpenAI</b> o <b>Anthropic</b>.
</p>

```
$ raycode
raycode · a raylang harness for local and remote models
────────────────────────────────────────────────────────────────
profile  llama (openai-compatible)
endpoint http://127.0.0.1:8080/v1/chat/completions
model    local-model
served   qwen2.5-coder-7b-instruct · ctx 32.8k
sampling max_tokens 4096 · temperature 0.20 · max_steps 12 · streaming
workspace /Users/roberto/Dev/mi-proyecto
tools    read_file, write_file, list_dir
         run_command is off; start with --allow-exec to enable the shell
────────────────────────────────────────────────────────────────
/help for commands · Ctrl-D to quit

› resume qué hace este repo y dónde está el bucle principal
⠙ thinking · step 2 · esc to stop 1.4s
```

---

## Instalación

Una orden, sin dependencias, sin toolchain:

```sh
curl -sSfL https://raw.githubusercontent.com/ray-language/raycode/main/install.sh | sh
```

Detecta la plataforma, se trae el binario de la última GitHub Release, comprueba su
SHA-256 y lo deja en `~/.local/bin/raycode`. Se puede afinar con variables de entorno:

| Variable | Para qué |
|---|---|
| `RAYCODE_VERSION` | instalar un tag concreto (`v0.1.0`) en vez del último |
| `RAYCODE_BIN_DIR` | directorio de instalación (por defecto `~/.local/bin`) |
| `RAYCODE_REPO` | otro `owner/repo` del que descargar |
| `RAYCODE_DRY_RUN` | imprime el plan y no descarga nada |

```sh
RAYCODE_VERSION=v0.1.0 RAYCODE_BIN_DIR=/usr/local/bin ./install.sh
```

Se publica para **Linux** y **macOS**, en x86-64 y arm64. En Windows va por WSL: el
editor de línea entra al terminal a través de `std/term`/`std/io`, que son Unix por debajo.

### Desde el código

Con el toolchain de [raylang](https://github.com/ray-language/raylang) instalado
(`curl -sSfL https://raylang.dev/install.sh | sh`) y Rust en el PATH para el build nativo:

```sh
ray fetch                                              # los paquetes, según ray.lock
ray build --native main.ray -o bin/raycode --release   # binario de código máquina
ln -sf "$PWD/bin/raycode" ~/.local/bin/raycode         # una vez
```

Hay que reconstruirlo tras cada cambio. Para probar sin reconstruir está
`bin/raycode-dev`, que ejecuta el fuente con `ray run` (28 ms) desde cualquier
directorio: como `ray run` resuelve las dependencias contra el directorio actual y no
contra el proyecto del archivo, el lanzador se coloca en el proyecto y manda el
directorio del usuario en `RAYCODE_WORKSPACE` — el **espacio de trabajo**, que el
banner muestra cuando no coincide con el del proceso.

Iterando sobre el propio harness, `ray dev` releva al ciclo de reconstruir a mano:

```sh
ray dev main.ray                       # relanza el REPL al guardar un .ray
RAYCODE_WORKSPACE=~/otro ray dev main.ray
```

Vigila los fuentes del proyecto (`.ray`, `.ray.html`, `ray.toml`) por sondeo de mtimes,
**compila antes de reiniciar** —un cambio a medio escribir imprime su diagnóstico y deja
en marcha el proceso anterior— y agrupa una ráfaga de guardados en un solo reinicio. No
es *hot reload*: es reinicio (SIGTERM al hijo), solo que con el arranque en milisegundos
el ciclo editar→ver son decenas de ms. Para un REPL eso significa que **cada reinicio se
lleva la conversación en curso**, así que vale para trabajar en `render`, `lineedit` o
`tools`, no para conversar. Y como `ray dev` se lanza desde el proyecto, el espacio de
trabajo es el propio raycode salvo que pases `RAYCODE_WORKSPACE`: eso es justo lo que
`bin/raycode-dev` automatiza para el uso normal desde otro directorio.

## Uso

```
raycode                                            # desde cualquier directorio
ray run                                            # llama.cpp en 127.0.0.1:8080
ray run main.ray -p anthropic                      # API de Anthropic
ray run main.ray -p openai -m gpt-4o-mini          # API de OpenAI
ray run main.ray --allow-exec "resume este repo"   # una sola petición, con shell
ray test                                           # las pruebas del harness
raycode --help                                     # banderas, entorno y ejemplos
raycode --version
```

Un turno del usuario dispara un bucle de herramientas hasta que el modelo responde;
cada petición se cronometra y se contabiliza. El binario no necesita nada alrededor
—ni el proyecto, ni las dependencias, ni el intérprete— y trabaja sobre el directorio
desde el que se invoca, que es lo que se quiere de un agente: `read_file`,
`write_file`, `list_dir`, `run_command` y el Tab operan ahí. Con un `.raycode/mcp.json`
se suman las herramientas de cualquier [servidor MCP](#servidores-mcp).

## Qué hace

- **Cuatro perfiles, tres protocolos, un bucle.** `llama` y `openai` hablan
  `POST /v1/chat/completions`; `anthropic` habla `POST /v1/messages` con bloques de
  contenido; `responses` (o `codex`) habla `POST /v1/responses`, que es donde OpenAI sirve
  sus modelos de razonamiento y de código —pedirlos en `chat/completions` da un 404— y que
  no es la misma API con otra ruta: el prompt es `instructions`, los mensajes son ítems con
  contenido tipado y la respuesta de una herramienta es un ítem sin rol. El agente no sabe
  con cuál está hablando: Chat Completions y Messages los habla el paquete
  [`llm`](https://github.com/ray-language/llm), con su modelo de conversación (`Message`,
  `ToolCall`, `Reply`); Responses, que `llm` no cubre, lo traduce `src/responses.ray` a ese
  mismo modelo.
- **Respuesta en directo.** Con `stream: true` el texto se pinta según llega, por
  bloques (y si el endpoint ignora el streaming y contesta un JSON normal, se lee como
  respuesta suelta en vez de quedarse en blanco): en cuanto un bloque cierra (una línea en blanco fuera de una cerca) ya es
  un documento completo y se renderiza. El indicador de actividad dura hasta el
  primer token. Se apaga al arrancar con `--no-stream` (o `RAYCODE_STREAM=off`).
- **Markdown en la respuesta.** El AST viene de `std/markdown` y aquí se pinta:
  negritas, cursivas, `código`, títulos, listas (anidadas y ordenadas), citas,
  reglas, enlaces, imágenes, **tablas GFM con su alineación** y bloques cercados
  (enmarcados a la anchura de su propio contenido, con el lenguaje en la esquina **y
  resaltado por sintaxis**), repartido por palabras al ancho de la ventana.
  Además fija el ritmo vertical: una línea en blanco alrededor de lo que abre
  sección —títulos, reglas, bloques de código, tablas—, nunca dos seguidas y
  ninguna en los bordes; y cada bloque del turno (herramienta, respuesta, uso)
  queda separado del siguiente. Sin color, las marcas simplemente desaparecen.
- **Código con color.** `src/syntax.ray` pinta lo que va dentro de una cerca: comentario,
  cadena, número y palabra clave, con un perfil por familia (ray/rust, js/ts/java/c, python,
  go, sh, json, toml/yaml, sql) y uno genérico para lo demás. Un `diff` se pinta por lados,
  que es lo que se mira en un parche. Es pequeño a propósito —no es un analizador, no sabe
  de ámbitos— porque empotrar el motor de ray-sublime, con sus 484 gramáticas
  `.sublime-syntax`, para pintar diez líneas de shell sería pagar un motor por un adorno. El
  estado cruza los saltos de línea, así que un comentario de bloque o una cadena sin cerrar
  siguen pintados en la línea siguiente. Y lo que nunca hace es tocar el texto: `text`,
  `output`, `markdown` y las cercas sin etiqueta salen tal cual, y de las demás se pinta lo
  que se ve, no lo que dice — un bloque de código sigue siendo copiable.
- **Actividad a la vista.** Mientras el modelo piensa y mientras una herramienta
  trabaja se dibuja un indicador con el tiempo transcurrido (`⠙ thinking · step 2
  1.4s`). Lo anima una fibra aparte: funciona porque la petición HTTP y el drenado
  del proceso **aparcan** la fibra que espera. Sin terminal no se dibuja nada, así
  que la salida por tubería sigue limpia.
- **El agente es un invitado en el proyecto.** Toda ruta que nombra el modelo pasa por
  `src/paths.ray` antes de que nadie abra nada, y se rechaza si sale del espacio de
  trabajo (los `..` se deshacen antes de comparar), si sigue estando fuera cuando opina
  el sistema de archivos (`fs.is_within_real`, de raylang 1.27.3: un enlace dentro de la
  carpeta que apunta a `/etc` no cuela), si el proyecto la excluye en su `.agentignore`,
  o si su nombre dice que guarda credenciales (`.env*`, `id_rsa`, `*.pem`, `credentials`,
  `secrets.json`…). Ninguna de las cuatro se puede apagar con una bandera: no son
  preguntas de consentimiento.
- **Cuánto pasa sin un sí.** Tres niveles (`--autonomy`, `/autonomy`): `ask` —lo normal
  con un terminal delante— pregunta antes de cada escritura y cada mandato; `edits`
  aplica las escrituras y sigue preguntando lo demás; `auto` no pregunta. Se contesta con
  una tecla: `y` esta vez, `a` siempre —y «siempre» presta el **programa**, no la línea
  (`make test` y `make ci` son una sola decisión), y solo cuando el mandato es UN mandato:
  una tubería, un `;` o un `$(…)` se preguntan por familiar que sea la primera palabra—,
  cualquier otra cosa es no. Un no no rompe la conversación: se le contesta a la llamada y
  el turno sigue. Sin terminal no hay a quién preguntar: se escribe pero no se ejecuta.
- **Cuatro maneras de portarse.** `--mode` / `/mode`: `ask` contesta preguntas, `plan`
  esboza los pasos sin darlos, `agent` (el de por defecto) lee, escribe y ejecuta, y
  `debug` busca la causa antes que el remedio. No es solo un párrafo en el prompt: a los
  dos modos que leen **no se les dan** las herramientas que cambian cosas, y pedirle por
  favor a un modelo que no toque nada es una petición, mientras que no darle `write_file`
  es un hecho.
- **Cambios por trozo, no por archivo.** `edit_file` sustituye un texto exacto —copiado
  del archivo, espacios incluidos— que tiene que aparecer **una sola vez**: ninguna vez
  casi siempre significa que el modelo lo escribió de memoria, y varias que no ha dicho
  cuál. Devuelve el parche con tres líneas de contexto, así que se ve dónde cayó. Cuesta
  una fracción de los tokens de reescribir el archivo entero, y no puede perder lo que no
  repitió.
- **Herramientas.** `read_file`, `edit_file`, `write_file`, `list_dir` y `search`
  siempre; `run_command` solo con `--allow-exec` (se ejecuta en streaming, con su plazo compuesto a mano:
  una fibra guardiana mata el grupo de proceso al vencer `timeout_ms`). Cada fallo — herramienta desconocida, argumentos rotos,
  error de E/S, `panic` — vuelve al modelo como texto para que se corrija, nunca
  tumba la sesión. `search` recorre el árbol saltándose la maquinaria (`.git`,
  `node_modules`, `target`…) y lo que el proyecto excluye, y de un mandato se devuelve la
  **cola** de la salida —que es donde una compilación dice qué falló, mientras que las
  primeras doscientas líneas de una suite son las que pasaron— más los archivos que git
  ve distintos después, porque `exit 0` no es lo mismo que «no pasó nada».
- **La traza, breve.** Por defecto, una línea por herramienta: qué se hizo
  (`⚙ read_file path: src/mcp.ray`) y de qué tamaño salió (`⎿ 120 lines · // Cliente MCP…`).
  Lo que se quiere saber de un paso intermedio es qué está pasando; el contenido de un
  archivo entre medias entierra la conversación en la que va dentro. Con `/verbose` baja
  todo: los argumentos largos —un fichero, un parche— como el código que son, sin escapar,
  con las primeras ocho líneas y cuántas quedan, y el resultado indentado.
- **Respuestas cortadas, dichas.** Si el proveedor corta la respuesta por el tope de
  tokens (`length` en OpenAI, `max_tokens` en Anthropic) el harness lo avisa en vez de
  dejar una frase a medias que parece completa. El tope por defecto es 4096 y se sube
  en caliente con `/set max-tokens N` (o `RAYCODE_MAX_TOKENS`). El cuerpo HTTP en sí
  no tiene tope: se lee hasta EOF.
- **Un error del proveedor, contado en palabras.** Un 401 dice que la clave fue rechazada y
  dónde mirarla; un 404 en un chat nombra el modelo, porque casi nunca es la URL —el catálogo
  salió de la misma base— sino un modelo que no se sirve en ese endpoint; el resto lleva el
  mensaje del propio proveedor. En vez del JSON crudo que venía por el cable. Lo que sí se va
  a reintentar conserva su `HTTP nnn`, que es por donde se reconoce.
- **El parámetro que el modelo no acepta, corregido solo.** Los dos protocolos han crecido
  por debajo de la misma URL: los modelos nuevos de OpenAI rechazan `max_tokens` y quieren
  `max_completion_tokens`, y los de razonamiento no aceptan ninguna temperatura que no sea la
  suya. El nombre se adivina por el host, pero la adivinanza no manda: cuando el proveedor se
  queja de un parámetro —un 400 que no es un fallo de red ni un error del usuario— el harness
  le hace caso, arregla la petición, lo dice por stderr y la reenvía, sin gastar reintento.
- **La clave, en el llavero del sistema.** Se busca en la bandera, luego en el entorno y
  luego en el llavero (Keychain en macOS, el Secret Service en Linux, el Credential Manager
  en Windows; `std/keychain`, de raylang 1.27.3). `/key` dice de dónde salió la que hay
  —nunca la clave, solo sus cuatro últimos caracteres y su origen—, `/key save` la guarda y
  `/key forget` la borra. Una máquina sin llavero sigue funcionando con el entorno, y no se
  la avisa de nada.
- **Caché de prompt en Anthropic.** El prompt de sistema y el catálogo de herramientas son
  el mismo texto en cada petición, y una ronda de herramientas hace otra petición que lo
  lleva entero otra vez: van marcados con `cache_control`, así que a partir de la segunda se
  cobran a una décima parte. Las lecturas de caché salen en `/usage`.
- **Un límite de tasa se espera como lo pidió el proveedor.** `Retry-After`, y si no viene,
  los segundos que el propio cuerpo dice en palabras («Please try again in 9.882s») — que es
  el único sitio donde lo dice un 429 en streaming. Con un tope de un minuto: un límite que
  se abre dentro de una hora no es algo que dormir.
- **Uso a la vista.** Cada turno cierra con tokens de entrada/salida, lecturas de
  caché, número de peticiones, latencia y tokens/s; `/usage` da el acumulado y una
  línea `counts` que dice de dónde salen las cifras. Un endpoint que no devuelve
  `usage` no se muestra como cero: el harness cuenta en local (~4 caracteres por
  token) y marca el resultado con `≈`.
- **Modelo a la vista.** Al arrancar se interroga al endpoint (`/props` de
  llama.cpp, `/v1/models/{id}` de OpenAI y Anthropic, y el catálogo `GET /v1/models`
  como respaldo) para mostrar qué hay cargado de verdad y con qué ventana de
  contexto. `/model` lista lo que ofrece el servidor —el sobre de OpenAI, un arreglo
  pelado o `{"models":[…]}`— y `/model <id>` cambia sin perder el hilo.
- **Bloques verbatim.** En el protocolo Anthropic los bloques del asistente se
  reenvían tal cual llegaron, así los bloques de razonamiento firmados sobreviven
  al bucle de herramientas.

## Edición de línea y autocompletado

El REPL trae su propio editor de línea (`src/lineedit.ray`), porque `input()` solo lee
líneas enteras y nunca ve un Tab ni una flecha. El modo crudo del terminal y la lectura
byte a byte con plazo salen de `std/term` y `std/io` (`term.raw`, `term.decode`,
`io.read_timeout`), que envuelven la libc por debajo.

| Tecla | Qué hace |
|---|---|
| `Tab` | completa: órdenes de barra en primera posición, rutas de archivo en cualquier otra |
| `↑` / `↓` | historial, persistido entre sesiones en `~/.raycode_history` (`RAYCODE_HISTORY`) |
| `←` / `→`, `Inicio`/`Fin` | mover el cursor (también `Ctrl-B`/`Ctrl-F`, `Ctrl-A`/`Ctrl-E`) |
| `Ctrl-U` / `Ctrl-K` / `Ctrl-W` | borrar hasta el principio / hasta el final / la palabra anterior |
| `Ctrl-L` | limpiar la pantalla |
| `Ctrl-C` | abandonar la línea en curso (no la sesión) |
| `Ctrl-D` | salir con la línea vacía; borrar el carácter bajo el cursor si no lo está |

La ventana puede cambiar de tamaño a mitad de escritura: mientras espera teclas, el
editor se despierta cada 250 ms, y si el ancho cambió repinta al nuevo. No hace falta
`SIGWINCH`: la espera de tecla ya tiene plazo, y el ancho se pregunta a `term.size()`.

La línea puede ser más ancha que el terminal: el repintado sube al principio del
bloque, borra de ahí hacia abajo y lo pinta entero, así que editar en medio de una
línea envuelta coloca el cursor donde toca. El ancho se pregunta a `term.size()`
(`std/term`), con 80 como último recurso cuando no hay terminal que responda.

Con Tab, un único candidato se inserta entero (los directorios acaban en `/` para poder
seguir bajando); varios candidatos insertan el prefijo común y, si no hay nada que
insertar, se listan. Una barra en primera posición que no case ninguna orden se trata
como ruta absoluta, así que `/tm`+Tab da `/tmp/`.

Sin terminal —una tubería, `ray test`, stdin redirigido— el editor se apaga solo y se
vuelve a `input()`: el harness sigue siendo guionizable. `std/term` es Unix por debajo;
en otras plataformas se cae al mismo camino. Si el proceso muere de forma anómala mientras editas
(un `kill` externo), el terminal puede quedar en modo crudo: `reset` lo devuelve a su
sitio.

## El terminal, siempre en su sitio

El modo crudo lo pone y lo quita `std/term.raw`, que restaura el estado anterior pase
lo que pase dentro —incluido un panic— y también al salir el proceso. Eso cierra de
raíz la clase de fallo en la que una sesión muerta en modo crudo envenena a las
siguientes (sin post-proceso de salida, un `\n` deja de devolver el carro y **toda**
la salida sale en escalera).

En modo crudo el terminal no traduce nada, así que la salida del turno devuelve el
carro a mano, también en los saltos de dentro de un bloque.

## Parar un turno

`ESC` (o `Ctrl-C`) detiene lo que esté ocurriendo: la petición al modelo o la
herramienta en marcha. El turno acaba ahí y vuelve el prompt.

Para que la tecla llegue en el momento, el terminal se pone en modo crudo durante
todo el turno —si no, `ESC` se quedaría en el búfer de línea hasta el siguiente
Enter— y una fibra la sondea con `io.read_timeout` mientras otra hace el trabajo. Lo que se
abandona sigue vivo hasta que termine solo: una petición HTTP en vuelo se descarta al
llegar, y un mandato de shell sigue corriendo hasta su propio `timeout_ms`.

Lo que **no** se abandona es la conversación: si el corte pilla una herramienta a
medias, sus llamadas se cierran con un resultado sintético (`stopped by the user`),
porque un `tool_use` sin su `tool_result` invalida el historial para el siguiente
turno. El modelo, además, se entera de que le pararon.

Mientras el turno trabaja se puede **escribir por adelantado**: lo tecleado se guarda y
aparece en la siguiente línea en cuanto vuelve el prompt. Si acababa en Enter, sale
solo: es un mensaje encolado.

El turno tiene un tope de pasos de herramienta (`max_steps`, 12 por defecto, `/set
max-steps`) que frena a un modelo que da vueltas. Al llegar, con un terminal delante,
raycode pregunta antes de parar: `c` concede otros tantos pasos y cualquier otra tecla
(o un minuto sin respuesta) corta el turno. Sin terminal, corta sin preguntar.

Una petición que falla por la red —sin conexión, lectura cortada o vencida, `429`, `5xx`—
se **reintenta** hasta tres veces con esperas de 1, 2 y 4 s antes de dar el error, que
entonces dice cuántos intentos hubo; en streaming solo mientras no se haya pintado nada.
Un `4xx` que no sea `429` es un error de la petición (clave, modelo, cuerpo) y se devuelve
a la primera. `-v` traza cada reintento.

## Órdenes del REPL

| Orden | Qué hace |
|---|---|
| `/help` | la lista de órdenes |
| `/usage` | tokens, peticiones y latencia de la sesión |
| `/model` | el modelo en uso y el catálogo del endpoint (`GET /v1/models`), con el actual marcado |
| `/model <id>` | cambia de modelo en caliente, conservando la conversación |
| `/models` | el catálogo como selector: `↑/↓` mueve, teclear filtra, `Enter` elige, `ESC` cancela |
| `/tools` | las herramientas expuestas al modelo, con su origen |
| `/mcp` | los servidores MCP: mandato, herramientas, recursos y último error |
| `/mcp reload` | reinicia los servidores MCP, conservando la conversación |
| `/resource <uri>` | mete un recurso MCP en la conversación (el modelo tiene `read_resource`) |
| `/set [clave valor]` | mandos en caliente: `max-tokens`, `temperature`, `max-steps`, `timeout-ms` (sin argumentos, los muestra junto a `stream`) |
| `/system <texto>` | reemplaza el prompt de sistema (vacío: lo muestra) |
| `/key [save\|forget]` | de dónde viene la clave; la guarda en el llavero del sistema o la borra |
| `/mode [nombre]` | para qué es el turno: `ask`, `plan`, `agent`, `debug` (sin argumento, los lista) |
| `/autonomy [nivel]` | cuánto corre sin un sí: `ask`, `edits`, `auto` (sin argumento, los lista con el actual marcado) |
| `/allow [programa]` | los programas prestados al agente (sin argumento, los lista) |
| `/reset` | olvida la conversación, conserva los totales |
| `/verbose` | traza peticiones y respuestas en stderr |
| `/exit` (o `/quit`) | salir (igual que Ctrl-D) |
| `ESC` | detiene el turno en marcha (el modelo o su herramienta) |

## Servidores MCP

Las herramientas de un servidor [MCP](https://modelcontextprotocol.io) entran en el
catálogo junto a `read_file` y compañía, sin que el bucle del agente distinga unas de
otras. Se declaran en `.raycode/mcp.json` del espacio de trabajo (o, si no existe, en
`~/.raycode/mcp.json`) con el mismo sobre que Claude Code y Claude Desktop, así que un
bloque se puede copiar tal cual:

```json
{
  "mcpServers": {
    "raylang": { "command": "ray", "args": ["mcp"] }
  }
}
```

El archivo se edita a mano, así que admite comentarios (`//`, `/* */`) y comas finales.

Campos por servidor: `command`, `args`, `env`, `dir` (relativo al espacio de trabajo)
y `disabled` para un servidor por stdio; `url` y `headers` (un `Authorization`, por
ejemplo) para uno remoto por HTTP:

```json
{
  "mcpServers": {
    "raylang": { "command": "ray", "args": ["mcp"] },
    "docs":    { "type": "http", "url": "https://mcp.example.com/mcp",
                 "headers": { "Authorization": "Bearer …" } }
  }
}
``` Cada herramienta se expone al modelo como `mcp__<servidor>__<tool>`
—`mcp__raylang__ray_check`—, así que no hay colisiones y el origen se lee en la traza.

```
tools    read_file, write_file, list_dir
         run_command is off; start with --allow-exec to enable the shell
mcp      raylang · ray mcp · 5 tools
```

**Opt-in por construcción**: sin archivo no hay servidores. Un servidor MCP es un
programa arbitrario que se lanza en nombre del usuario, y por eso el banner dice cuál,
con qué mandato y qué aportó. Un servidor que no arranca, que tarda más de 5 s o que
contesta basura no tumba nada: se marca en rojo con la causa, la sesión sigue con el
resto y `/mcp reload` reinicia todos los servidores sin perder la conversación.

El transporte es **stdio, una sesión por servidor**: cada servidor se lanza una vez al
abrir la sesión, con su stdin abierto (`stdin_pipe` de `std/process`), recibe el apretón
de manos (`initialize`, `initialized`) y desde ahí cada `tools/call` es una línea JSON-RPC
que espera su respuesta por `id`. El proceso lo posee una sola fibra —un actor por
servidor— y el resto del harness le habla por canal, que es lo que permite que la llamada
salga desde la fibra que atiende cada paso. Vale por tanto para servidores con estado, y
el arranque se paga una vez: una llamada a `ray mcp` cuesta unos 20 ms. Una llamada tiene
60 s; si el servidor no contesta se mata, el modelo recibe el error, y la siguiente
petición lo relanza —lo mismo si muere por su cuenta. Al salir, raycode cierra el stdin
de cada servidor y espera a que termine (a la fuerza tras 2 s). Las `instructions` que
un servidor declara en `initialize` se añaden al prompt de sistema, etiquetadas con su
nombre (`/system` muestra solo la parte del usuario; `/mcp` enseña las del servidor).

Por **HTTP** el cliente habla el *Streamable HTTP* del protocolo: cada petición es un
`POST` con la línea JSON-RPC, y la respuesta llega como JSON o como flujo SSE del que se
toma el evento con la misma `id`. La sesión la identifica la cabecera `Mcp-Session-Id`
que devuelve el `initialize`; un 404 con ella se entiende como sesión caducada, se vuelve
a inicializar y se reintenta una vez. Al salir se manda el `DELETE` de cierre. Mismo actor
y mismo canal que por stdio: el resto del harness no distingue un transporte del otro. El
transporte antiguo "HTTP+SSE" (un `GET /sse` con evento `endpoint`) no está soportado.
Los resultados llegan al modelo como texto: los bloques `text` tal cual, los demás
resumidos (`[image 12 KiB]`), e `isError` por el mismo camino que cualquier fallo de
herramienta —error legible, nunca un panic.

**Recursos.** Lo que un servidor publica por `resources/list` entra de dos maneras. El
modelo recibe una herramienta `read_resource` cuya descripción lleva el catálogo (URI,
nombre y descripción de cada recurso), así que puede leer `raylang://llms.txt` cuando las
instrucciones del servidor se lo piden, con un tope de 64 KiB por lectura. Y el usuario
tiene `/resource <uri>`, que lee el recurso entero y lo mete en la conversación como un
turno propio —lo que haría pegándolo—, diciendo cuántos caracteres y tokens aproximados
costó. Los recursos binarios se resumen (`[blob 12 KiB image/png]`).

Con `ray mcp` el bucle es el de escribir raylang y verificarlo en el mismo turno:

```
› escribe en fib.ray una función fib(n) y comprueba que compila
⚙ write_file path: fib.ray
  content · 3 lines
  │ fn fib(n: int) -> int {
  │     if (n < 2) { n } else { fib(n - 1) + fib(n - 2) }
  │ }
  │ wrote 118 bytes to fib.ray
⚙ mcp__raylang__ray_check path: fib.ray
  │ exit: 0
  │ ok: 'fib.ray' compiles
```

Banderas: `--mcp-config <ruta>` fuerza un archivo concreto y `--no-mcp` apaga todo;
entorno: `RAYCODE_MCP_CONFIG` y `RAYCODE_MCP=off`.

## Configuración

Banderas: `-p/--provider`, `-u/--base-url`, `-m/--model`, `-k/--api-key`,
`-s/--system`, `--max-tokens`, `-t/--temperature`, `--timeout-ms`, `--max-steps`,
`--no-stream`, `--allow-exec`, `--mcp-config`, `--no-mcp`, `-v/--verbose`,
`-H/--header "Nombre: valor"` (repetible), `-h/--help`, `-V/--version`. Lo que sobre en
la línea de órdenes es la petición de un solo turno.

Toda petición lleva `User-Agent: raycode/<versión>` y `x-opencode-session`, un id de
conversación estable que `/reset` renueva: son las dos cosas que un proxy como
[opencode Go](https://opencode.ai/docs/go/) exige para enrutar y cachear. Una cabecera
puesta con `-H` manda sobre cualquiera de las del harness.

Entorno: `RAYCODE_PROFILE`, `RAYCODE_BASE_URL`, `RAYCODE_MODEL`, `RAYCODE_API_KEY`,
`ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `RAYCODE_SYSTEM`, `RAYCODE_MAX_TOKENS`,
`RAYCODE_TEMPERATURE`, `RAYCODE_MAX_STEPS`, `RAYCODE_TIMEOUT_MS`, `RAYCODE_STREAM`,
`RAYCODE_MCP_CONFIG`, `RAYCODE_MCP`, `NO_COLOR` (o `RAYCODE_NO_COLOR`).

## Estructura

| Archivo | Qué vive ahí |
|---|---|
| `main.ray` | banner, REPL, órdenes de barra, modo de un solo turno |
| `src/lineedit.ray` | editor de línea: historial, edición y autocompletado con Tab |
| `src/picker.ray` | selector de lista con flechas y filtro (`/models`) |
| `src/spinner.ray` | el indicador de actividad, dibujado por una fibra mientras la otra espera |
| `src/render.ray` | el AST de `std/markdown` pintado: tema ANSI, tablas, reparto y ritmo |
| `bin/raycode` | el binario nativo instalado (se reconstruye con `ray build --native`) |
| `bin/raycode-dev` | lanzador de desarrollo: el fuente con `ray run` y espacio de trabajo explícito |
| `src/config.ray` | perfiles, entorno, banderas, URL del endpoint |
| `src/bridge.ray` | la configuración de raycode convertida a la del paquete `llm` |
| `src/responses.ray` | adaptador `/v1/responses` (la API que `llm` no cubre) |
| `src/client.ray` | el transporte: `llm` para Chat Completions y Messages, el propio para Responses; sondeo del modelo |
| `src/tools.ray` | catálogo de herramientas y su ejecución protegida |
| `src/mcp.ray` | `mcp.json`, el estado de cada servidor y los nombres `mcp__…` del catálogo; el transporte (stdio y HTTP) es el del paquete `mcp` |
| `src/agent.ray` | el bucle: pedir → ejecutar herramientas → repetir |
| `src/usage.ray` | contabilidad de tokens, peticiones y latencia |
| `src/ui.ray` | color ANSI y formateadores de terminal |
| `tests/harness_test.ray` | pruebas de configuración, protocolos, contabilidad y MCP |
| `install.sh` | instalador del binario desde la GitHub Release |
| `.github/workflows/release.yml` | compila y publica los binarios al empujar un tag `v*` |

Dependencias: los paquetes `llm` (conversación con el modelo en los dialectos de Anthropic y
de Chat Completions: cuerpos, streaming, reintentos, la corrección de parámetros que el
proveedor rechaza) y `net` (`net/http`, para Responses y el sondeo), declarados desde el
índice en `ray.toml` y fijados en `ray.lock`; `mcp` (el cliente MCP: sesiones por stdio y
Streamable HTTP, relanzar un servidor caído, reabrir una sesión caducada) y `agent`, declarado
para cuando cubra lo que el bucle de `src/agent.ray` necesita (parar una herramienta en curso,
Responses). Todo lo demás sale de la **biblioteca estándar de raylang**, no
de código propio ni de terceros: `std/markdown` parsea la respuesta del modelo (aquí
solo se pinta el AST), `std/term` da el modo crudo, la decodificación de teclas y el
tamaño de la ventana, `std/io` la lectura con plazo, y `std/json`, `std/process`,
`std/fs`, `std/time` y `std/math` completan el resto.

## Publicar una versión

`.github/workflows/release.yml` se dispara al empujar un tag `vX.Y.Z`:

```sh
# ray.toml, VERSION en src/config.ray y el tag tienen que decir lo mismo — el workflow
# lo comprueba y falla si no
git tag -a v0.1.0 -m "raycode 0.1.0"
git push origin v0.1.0
```

Crea la Release del tag con notas autogeneradas y, en paralelo, compila en cuatro
runners —Linux x86-64/arm64 y macOS Intel/Apple Silicon—, pasa `ray test` y sube
`raycode-<target>.tar.gz` con su `.sha256`. Cada plataforma compila **nativa** en su
propio runner y con `--target` explícito: así se queda el perfil de release
(`opt3 + LTO gordo + codegen-units=1`) sin el `target-cpu=native` que lo ataría a la
CPU del runner. Los assets no llevan la versión en el nombre, de modo que `install.sh`
puede pedir `releases/latest/download/…` sin pasar por la API de GitHub.

El toolchain de raylang se instala en cada runner desde su propia Release con el mismo
`install.sh` que usa un desarrollador, fijado a la versión `RAYLANG_VERSION` del workflow
para que una release de raycode sea reproducible; `ray fetch` trae los paquetes según
`ray.lock`. No hace falta ningún secreto.

`workflow_dispatch` ejecuta lo mismo sin tocar ninguna Release: compila, prueba y deja
los binarios como artefactos de la ejecución. Sirve para estrenar el pipeline antes de
cortar el primer tag.
