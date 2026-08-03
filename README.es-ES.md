## Lenguaje

Una solicitud directa:

```sh
./ds4 -p "Explica los principios de Redis streams en un párrafo."
```

Sin `-p` inicia el modo de interacción:

```sh
./ds4
ds4>
```

La interfaz interactiva es un verdadero chat multi-turno DS4. Mantiene el transcript de chat renderizado y el checkpoint en vivo del gráfico KV, de modo que cada turno extiende la conversación anterior. Los comandos útiles son `/help`, `/think`, `/think-max`, `/nothink`, `/ctx N`, `/read FILE` y `/quit`. Ctrl+C interrumpe la generación actual y regresa a `ds4>`.

La CLI predetermina el modo de pensamiento. Usa `/nothink` o `--nothink` para respuestas directas. `--mtp MTP.gguf --mtp-draft 2` habilita la ruta opcional de decodificación especulativa; es útil solo para decodificación codiciosa, actualmente usa una compuerta de confianza (`--mtp-margin`) para evitar aceptaciones lentas parciales y debería ser tratado como una ruta experimental de ligera mejora de velocidad.

## Servidor

Iniciar un servidor local compatible con OpenAI/Anthropic:

```sh
./ds4-server --ctx 100000 --kv-disk-dir /tmp/ds4-kv --kv-disk-space-mb 8192
```

Usa `--chdir /path/to/ds4` al iniciar `ds4-server` desde otro directorio, para que los archivos relativos al runtime como `metal/*.metal` se resuelvan desde el árbol del proyecto.

El servidor mantiene un backend/caché KV mutable en memoria, de modo que los clientes sin estado que reenvían una versión más larga del mismo prompt pueden reutilizar el prefijo compartido en lugar de prefillear desde el token cero.

Puntos finales compatibles:

- `GET /v1/models`
- `GET /v1/models/deepseek-v4-flash`
- `GET /v1/models/deepseek-v4-pro`
- `POST /v1/chat/completions`
- `POST /v1/responses`
- `POST /v1/completions`
- `POST /v1/messages`

Los endpoints de Flash y PRO son alias de compatibilidad. Ambos reportan el modelo cargado actualmente desde el GGUF pasado con `-m`; el nombre del endpoint no selecciona un modelo diferente.

`/v1/chat/completions` acepta los parámetros habituales de estilo OpenAI: `messages`, `max_tokens`/`max_completion_tokens`, `temperature`, `top_p`, `top_k`, `min_p`, `seed`, `stream`, `stream_options.include_usage`, `tools` y `tool_choice`. Los esquemas de herramientas son renderizados en el formato DSML de DeepSeek, y las llamadas a herramientas DSML generadas son mapeadas de vuelta a llamadas a herramientas OpenAI.

`/v1/responses` acepta el estilo Responses de OpenAI: `input`, `instructions`, `tools`, `tool_choice`, `max_output_tokens`, `temperature`, `top_p`, `stream` y `reasoning`. Es el endpoint preferido para Codex CLI. El servidor mantiene continuaciones Responses ligadas a estado vivo cuando es posible, y puede caer en el mismo DSML rendering y reutilización de prefijo KV usado por chat completions.

`/v1/messages` es el endpoint compatible con Anthropic usado por clientes de estilo Claude Code. Acepta `system`, `messages`, `tools`, `tool_choice`, `max_tokens`, `temperature`, `top_p`, `top_k`, `stream`, `stop_sequences` y controles de pensamiento. Los usos de herramientas son retornados como bloques `tool_use` de Anthropic.
Los endpoints de chat, Responses y Anthropic soportan streaming SSE. En modo de pensamiento, el razonamiento es fluyente en la forma nativa del API en lugar de ser mezclado en texto final. El streaming OpenAI chat también fluye llamadas a herramientas tan pronto como la invocación DSML es reconocida: el header de herramienta es enviado primero, luego bytes de parámetros son adelantados como deltas `tool_calls[].function.arguments` mientras la generación continúa. El endpoint Anthropic fluye pensamiento y texto en vivo, luego emite bloques `tool_use` estructurados cuando el bloque de herramienta generado es completo.
El endpoint Responses fluye el ciclo de vida de Responses esperado por Codex, incluyendo eventos `response.output_text.delta`, función-argumentos eventos de llamada, y terminales `response.completed` / `response.incomplete` / `response.failed` eventos.

Para clientes JavaScript en browser servidos desde otro origen, inicia el servidor con `--cors` para emitir encabezados `Access-Control-Allow-*`. Esto solo cambia encabezados HTTP; no expone el servidor en la LAN. Usa `--host 0.0.0.0` explícitamente cuando máquinas remotas deberían ser capaces de conectarse.

### Manejo y canonización de llamadas a herramientas

DeepSeek V4 emite llamadas a herramientas como [DSML text](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro/blob/main/encoding/README.md). Los agentes clientes no envían ese mismo texto de vuelta en la siguiente solicitud: envían normalizados objetos JSON de llamadas a herramientas OpenAI/Anthropic. **Si el servidor re-renderizara esos objetos ligeramente diferentes, el prefijo de bytes renderizado no coincidiría con el checkpoint vivo de KV** y el siguiente turno tendría que ser reconstruido.

La primera línea de defensa es la reproducción exacta. Cada llamada a herramienta obtiene un ID de API no adivinable, y el servidor recuerda `tool id -> exacto bloque DSML muestreado` en un mapa en-memoria limitado respaldado por árboles radix. Cuando el cliente luego envía ese ID de herramienta, el renderizador de prompts usa los bytes DSML exactos que el modelo muestreó, no una aproximación recién formateada. Este mapa también puede ser guardado dentro de los archivos de caché KV, así la reproducción exacta sobrevive reinicios del servidor para historias guardadas.

**La canonización es solo la ruta de respaldo**. Si el bloque DSML exacto está ausente, o la reproducción exacta de DSML está deshabilitada con `--disable-exact-dsml-tool-replay`, el servidor renderiza un DSML determinista desde el objeto JSON de la herramienta. Después de un turno de llamada a herramienta, compara el stream de tokens vivos con el prompt que el siguiente cliente solicitará. Si es necesario, reescribe el checkpoint vivo, o cae en un snapshot de disco KV más viejo y re-reproduce solo el sufijo. Esto mantiene la continuación del modelo alineada con el transcript del API sin estado.

Durante la generación, el servidor también trata la sintaxis DSML diferenciablemente del payload. Cuando el modelo está emitiendo estructura estable del protocolo como tags DSML, headers de parámetros, puntuación JSON, o marcadores de cierre, el muestreo es forzado a `temperature=0` así la llamada a herramienta se mantiene parseable. Este modo codicioso **no** se aplica a payloads de argumentos: cuerpos de parámetros `string=true` y valores string JSON, incluyendo contenidos de archivos y texto de edición, usan los ajustes normales de muestreo de la solicitud. Esa separación es importante: la decodificación determinista es útil para la sintaxis, pero puede crear texto repetido cuando se aplica a cuerpos largos de código o archivos.

Mínimo ejemplo OpenAI:

```sh
curl http://127.0.0.1:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model":"deepseek-v4-flash",
    "messages":[{"role":"user","content":"Lista tres principios de diseño de Redis."}],
    "stream":true
  }'
```

### Uso del cliente agente

`ds4-server` puede ser usado por agentes de codificación locales que hablan chat completions compatible con OpenAI. Inicia el servidor primero, y establece el límite de contexto del cliente no mayor que el valor `--ctx` que iniciaste el servidor con:

```sh
./ds4-server --ctx 100000 --kv-disk-dir /tmp/ds4-kv --kv-disk-space-mb 8192
```

Puedes usar un contexto más grande y una caché más grande si lo deseas. El contexto completo de 1M tokens va a usar más o menos 26GB de memoria (solo el compresor de indexer será como 22GB), así configura un contexto que tenga sentido en tu sistema. Con 128GB de RAM querrás ejecutar las cuantizaciones de 2 bits, que ya son 81GB, 26GB probablemente sean demasiado, así un contexto de ventana de 100~300k tokens es más sabio. Sin embargo, usuarios reportaron ser capaces de ejecutar cuantizaciones de 2 bits con 250k de contexto en un Mac con solo 96GB de memoria del sistema: asegúrate de matar procesos que usan demasiada memoria, si planeas hacerlo ;).

El límite de 384000 de salida evita límites de tokens ya que el modelo es capaz de generar respuestas muy largas de otra manera (hasta 384k tokens). El servidor aún para cuando la ventana de contexto configurada está llena.

Para **opencode**, añade un proveedor y una entrada de agente a `~/.config/opencode/opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "ds4": {
      "name": "ds4.c (local)",
      "npm": "@ai-sdk/openai-compatible",
      "options": {
        "baseURL": "http://127.0.0.1:8000/v1",
        "apiKey": "dsv4-local"
      },
      "models": {
        "deepseek-v4-flash": {
          "name": "DeepSeek V4 Flash (ds4.c local)",
          "limit": {
            "context": 100000,
            "output": 384000
          }
        }
      }
    }
  },
  "agent": {
    "ds4": {
      "description": "DeepSeek V4 Flash servido por ds4-server local",
      "model": "ds4/deepseek-v4-flash",
      "temperature": 0
    }
  }
}
```

Para **Pi**, añade un proveedor a `~/.pi/agent/models.json`:

```json
{
  "providers": {
    "ds4": {
      "name": "ds4.c local",
      "baseUrl": "http://127.0.0.1:8000/v1",
      "api": "openai-completions",
      "apiKey": "dsv4-local",
      "compat": {
        "supportsStore": false,
        "supportsDeveloperRole": false,
        "supportsReasoningEffort": true,
        "supportsUsageInStreaming": true,
        "maxTokensField": "max_tokens",
        "supportsStrictMode": false,
        "thinkingFormat": "deepseek",
        "requiresReasoningContentOnAssistantMessages": true
      },
      "models": [
        {
          "id": "deepseek-v4-flash",
          "name": "DeepSeek V4 Flash (ds4.c local)",
          "reasoning": true,
          "thinkingLevelMap": {
            "off": null,
            "minimal": "low",
            "low": "low",
            "medium": "medium",
            "high": "high",
            "xhigh": "xhigh"
          },
          "input": ["text"],
          "contextWindow": 100000,
          "maxTokens": 384000,
          "cost": {
            "input": 0,
            "output": 0,
            "cacheRead": 0,
            "cacheWrite": 0
          }
        }
      ]
    }
  }
}
```

Opcionalmente hazlo el modelo predeterminado de Pi en `~/.pi/agent/settings.json`:

```json
{
  "defaultProvider": "ds4",
  "defaultModel": "deepseek-v4-flash"
}
```

Para **Codex CLI**, usa el API de respuestas de cable:

```toml
[model_providers.ds4]
name = "DS4"
base_url = "http://127.0.0.1:8000/v1"
wire_api = "responses"
stream_idle_timeout_ms = 1000000
```

Luego ejecuta:

```sh
codex --model deepseek-v4-flash -c model_provider=ds4
```

Para **Claude Code**, usa el endpoint compatible con Anthropic. Un wrapper como este coincide con la configuración local `~/bin/claude-ds4`:

```sh
#!/bin/sh
unset ANTHROPIC_API_KEY

export ANTHROPIC_BASE_URL="${DS4_ANTHROPIC_BASE_URL:-http://127.0.0.1:8000}"
export ANTHROPIC_AUTH_TOKEN="${DS4_API_KEY:-dsv4-local}"
export ANTHROPIC_MODEL="deepseek-v4-flash"

export ANTHROPIC_CUSTOM_MODEL_OPTION="deepseek-v4-flash"
export ANTHROPIC_CUSTOM_MODEL_OPTION_NAME="DeepSeek V4 Flash local ds4"
export ANTHROPIC_CUSTOM_MODEL_OPTION_DESCRIPTION="ds4.c local GGUF"

export ANTHROPIC_DEFAULT_SONNET_MODEL="deepseek-v4-flash"
export ANTHROPIC_DEFAULT_HAIKU_MODEL="deepseek-v4-flash"
export ANTHROPIC_DEFAULT_OPUS_MODEL="deepseek-v4-flash"
export CLAUDE_CODE_SUBAGENT_MODEL="deepseek-v4-flash"

export CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1
export CLAUDE_CODE_DISABLE_NONSTREAMING_FALLBACK=1
export CLAUDE_STREAM_IDLE_TIMEOUT_MS=600000

exec "$HOME/.local/bin/claude" "$@"
```

Claude Code puede enviar un prompt inicial grande, a menudo alrededor de 25k tokens, antes de empezar a hacer trabajo útil. Mantén `--kv-disk-dir` habilitado: después del primer prefill costoso, la caché KV en disco permite que continuaciones o sesiones reiniciadas reutilicen el prefijo guardado en lugar de procesar el prompt completo de nuevo.

## Modos de pensamiento

DeepSeek V4 Flash tiene distintos modos no-pensamiento, pensamiento y Think Max. El servidor predetermina el modo de pensamiento. `reasoning_effort=max` solicita Think Max, pero solo se aplica cuando el tamaño de contexto es grande suficiente para la recomendación de la tarjeta modelo; contextos más pequeños caen en pensamiento normal. `reasoning_effort=xhigh` de OpenAI aún mapea a pensamiento normal, no Think Max.

Para respuestas directas, usa `thinking: {"type":"disabled"}`, `think:false` o un alias de modelo sin pensamiento como `deepseek-chat`.

## Caché KV en disco

Las APIs de chat/completions son sin estado: los agentes clientes usualmente reenvían toda la conversación en cada solicitud. `ds4-server` primero intenta la barata comprobación de prefijo de tokens exactos, luego cae en comparar los bytes de prompt renderizado con los bytes decodificados del checkpoint. El checkpoint vivo en memoria cubre la sesión actual; la caché KV hace prefijos útiles sobrevivir cambios de sesión y reinicios del servidor.

Por razones de memoria actualmente hay solo una caché KV viva en memoria. Cuando una nueva sesión no relacionada la reemplaza, el checkpoint viejo solo puede ser reanudado sin reprocesamiento si fue escrito a la caché KV en disco. En otras palabras, la caché en memoria maneja la sesión activa; la caché en disco es el mecanismo de reanudación para diferentes sesiones.

Habilítala con:

```sh
./ds4-server --kv-disk-dir /tmp/ds4-kv --kv-disk-space-mb 8192
```

La clave de la caché es el SHA1 del prefijo de bytes renderizado, y los archivos son nombrados `<sha1>.kv`. El payload DS4 aún almacena los IDs de tokens exactos y el estado del gráfico para ese prefijo. Esto importa para chats continuados: el modelo puede haber generado un token cuyo texto decodificado es luego enviado de vuelta por un cliente como dos tokens canónicos. Un hit de prefijo de bytes renderizado puede aún reutilizar el checkpoint y tokenizar solo el sufijo nuevo.
El archivo es intencionalmente escrito con I/O ordinaria `read`/`write`, no `mmap`, así restaurar entradas de caché no añade más mapeos VM a un proceso que ya mapea el modelo.

Las llamadas a herramientas también mantienen un mapa de reproducción DSML exacto limitado en RAM claveado por IDs de herramientas API no adivinables, así el historial JSON del cliente puede ser renderizado de vuelta al texto DSML exacto muestreado. El mapa RAM mantiene hasta 100000 IDs por defecto; túnelos con `--tool-memory-max-ids`. Usa `--disable-exact-dsml-tool-replay` para deshabilitar esto y caer en la renderización DSML canónica desde JSON.

En disco, un archivo de caché es:

```text
KVC header fijo, 48 bytes
u32 rendered_text_bytes
rendered_text_bytes de texto UTF-8-ish token
Payload de sesión DS4, payload_bytes del header de KVC
sección opcional de mapa de ID de herramienta
```

El header fijo es little-endian:

```text
0   u8[3]  magic = "KVC"
3   u8     version = 1
4   u8     routed expert quant bits, actualmente 2 o 4
5   u8     razón de guardado: 0 desconocido, 1 frío, 2 continuado, 3 evict, 4 apagado
6   u8     flags de extensión, bit 0 = map de ID de herramienta añadido
7   u8     reservado
8   u32    token count cached
12  u32    hit count
16  u32    tamaño de contexto para el que el snapshot fue escrito
20  u8[4]  reservado
24  u64    tiempo Unix de creación
32  u64    tiempo Unix de último uso
40  u64    DS4 session payload byte count
```

El texto renderizado es el texto decodificado del token para el prefijo de caché. Es tanto el prefijo inspeccionable por humanos como la identidad de lookup: su SHA1 es el nombre del archivo, y un archivo es reutilizable solo cuando esos bytes son un prefijo del prompt entrante renderizado. Después de cargar, los tokens de checkpoint exactos del payload DS4 permanecen autoritarios, y solo el texto del sufijo entrante después de los bytes cacheados es tokenizado.

La sección opcional de mapa de ID de herramienta está presente solo cuando el bit de extensión header 0 está puesto. Las secciones añadidas usan orden fijo de bits, así futuros bits de extensión pueden añadir campos sin ambigüedad. El mapa almacena IDs de API de herramientas no adivinables de vuelta al bloque DSML exacto que el modelo muestreó. Solo mapeos cuyos bloques DSML están presentes en el texto renderizado cached son almacenados. Esto permite que servers reiniciados rendericen historial de cliente de vuelta a texto DSML exacto como la salida del modelo original, incluso si el cliente reordena argumentos JSON.

La sección actual de mapa de ID de herramienta es:

```text
0   u8[3]  magic = "KTM"
3   u8     version = 1
4   u32    entry count

Para cada entrada:
0   u32    tool id byte length
4   u32    sampled DSML byte length
8   bytes  tool id
... bytes  exact sampled DSML block
```

La sección es memoria auxiliar de reproducción, no estado del modelo. Un hit de caché restaura el payload de sesión primero, luego carga el mapa si está presente. Antes de renderizar una solicitud, el servidor también puede escanear archivos de caché para los IDs de herramientas presentes en el historial del cliente y cargar solo esos mapeos, así una reproducción DSML exacta puede sobrevivir reinicios del servidor incluso cuando el snapshot de KV que coincide no es el que finalmente se usa para el hit de prefijo renderizado.

El payload de sesión DS4 empieza con trece campos `u32` little-endian:

```text
0   magic = "DSV4"
1   payload version = 1
2   saved context size
3   prefill chunk size
4   raw KV ring capacity
5   raw sliding-window length
6   compressed KV capacity
7   checkpoint token count
8   layer count
9   raw/head KV dimension
10  indexer head dimension
11  vocabulary size
12  live raw rows serialized below
```

Luego almacena:

- `u32[token_count]` checkpoint token IDs.
- `float32[vocab_size]` logits para el token siguiente después de ese checkpoint.
- `u32[layer_count]` counts de filas de atención comprimidas.
- `u32[layer_count]` counts de filas de indexer ratio-4.
- Para cada capa: las filas vivas de KV de ventana deslizante, escritas en orden de posición lógica en lugar de orden física del anillo.
- Para capas comprimidas: filas vivas de KV comprimidas y tensores de frontera del compresor.
- Para capas ratio-4 comprimidas: filas vivas del indexer
