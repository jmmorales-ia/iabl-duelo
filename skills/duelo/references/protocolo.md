# Protocolo del intercambio

El script hace una petición a la Responses API de OpenAI. Claude gestiona los
archivos locales, la réplica y la respuesta final. No hace falta API key de
Anthropic.

## Paquete

Las claves del JSON van en inglés porque el script las valida así; el contenido va
en español.

```json
{
  "task": "¿Subo mi mentoría de IA de 500 € a 700 € al mes?",
  "answer": "Sí. A 700 € ganas un 40 % más con los mismos clientes.",
  "context": "Modo: --precio. No hay datos de retención ni de demanda.",
  "round": 1,
  "history": [],
  "claims": [
    {"id": "C1", "text": "El nuevo precio genera un 40 % más de facturación total."}
  ]
}
```

`task`, `answer`, `round` y `history` son obligatorios. `context` y `claims` son
opcionales. Los campos de texto no pueden estar vacíos, salvo `context`, que puede
omitirse si no hay nada que añadir. Las afirmaciones llevan IDs únicos y estables.
`round` debe ser 1, 2 o 3. Si el usuario eligió un modo IABL (`--oferta`,
`--precio`, `--copy`, `--propuesta`, `--diagnostico`), indícalo al principio de
`context`.

En la ronda 2, `history` contiene el primer intercambio completado:

```json
[
  {
    "round": 1,
    "critic": "La crítica real que devolvió el crítico.",
    "response": "La réplica breve de Claude a las objeciones y la respuesta revisada."
  }
]
```

En la ronda 3, incluye las rondas 1 y 2 en orden. Conserva el texto real del
crítico; no lo reescribas para que parezca que está de acuerdo. El `answer` de
primer nivel es siempre la respuesta actual. Guarda la original en `inicial.md`.
El paquete tiene un límite de 128 KiB y de 100 000 caracteres entre todos los
campos de texto. Si el script rechaza un paquete demasiado grande, reduce la tarea
o el contexto de forma explícita en lugar de recortar historial relevante en
silencio.

## Archivos de la partida

```text
.duelo/<partida-unica>/
  inicial.md
  ronda-1.packet.json
  ronda-1.critic.json
  ronda-1.replica.md
  ronda-2.packet.json       # solo si hace falta
  ronda-2.critic.json
  ronda-2.replica.md
  ronda-3.packet.json       # solo si hace falta
  ronda-3.critic.json
  ronda-3.replica.md
  final.md
```

El script se niega a sobrescribir un archivo de salida. Un resultado correcto
contiene `status`, `round`, `model`, `response_id`, `critique` y `usage`. Conserva
esos metadatos. `usage` son tokens que informa la API, no un coste en euros. Los
paquetes y réplicas se quedan en local; a OpenAI solo se envían el paquete
preparado y las instrucciones del crítico. La key se lee del entorno del proceso y
nunca va en un paquete ni en un registro.

## Controles

```bash
python3 "${CLAUDE_SKILL_DIR}/scripts/duelo.py" critique \
  --packet ".duelo/PARTIDA/ronda-1.packet.json" \
  --output ".duelo/PARTIDA/ronda-1.request.json" \
  --dry-run
```

El `--dry-run` valida el paquete y guarda la petición prevista sin key ni conexión.
Sirve para ver exactamente qué saldría de tu máquina. No es una respuesta del
modelo y no completa ninguna ronda.

Usa `critique --help` para ver `--model`, `--timeout` y `--max-output-tokens`. El
límite por defecto es de 8192 tokens de salida por llamada, incluidos los de
razonamiento. Un límite de tokens no es un presupuesto en euros. No lo subas ni
repitas peticiones dudosas sin que el usuario esté de acuerdo. El script no hace
reintentos automáticos ni envía herramientas de navegación o ejecución.

La petición usa `store: false`. Eso no garantiza retención cero; siguen aplicando
las políticas de datos de la cuenta y la API de OpenAI. El script solo envía
peticiones a `https://api.openai.com/v1/responses`.

## Modo manual

Genera una petición con `--dry-run`. Dale al usuario `request.body.instructions` y
el texto JSON de `request.body.input[0].content[0].text` para que lo pegue en otro
modelo, sin los campos propios de la API. Pídele que pegue de vuelta la respuesta
real de ese modelo. No digas que has entrado en su cuenta de ChatGPT ni que has
verificado qué modelo usó. Guarda la crítica en `ronda-N.manual.json`, separada del
formato de la API:

```json
{
  "mode": "manual",
  "round": 1,
  "origin": "user-provided",
  "model": "unknown",
  "verified": false,
  "critique": "La respuesta real del otro modelo, pegada por el usuario."
}
```

Cambia `model` por el modelo que diga el usuario solo si lo indica. No inventes
IDs de respuesta ni uso de tokens. Sigue el mismo proceso de afirmaciones y
revisión; un intercambio cuenta cuando están la crítica real y la réplica de
Claude. No hacen falta credenciales de API. Las respuestas manuales nunca se
presentan como verificadas por la API; generar el prompt no completa ningún
intercambio.

## Ejemplo: el límite de las pruebas

En la pregunta de la mentoría, pasar de 500 € a 700 € es subir el precio un 40 %.
La facturación solo sube un 40 % si no se va ningún cliente. Con un 70 % de
retención, la facturación queda en `700 × 0,70 / 500 = 0,98` de la anterior. El
punto de equilibrio está en `500 / 700 ≈ 71,43 %` de retención, sin contar costes
ni demanda nueva.

Esos cálculos no demuestran ni una predicción de un 30 % de bajas ni que el cambio
vaya a salir bien en 90 días. Se mantiene la aritmética, se corrige la afirmación
de facturación incondicional y se marca la retención y la demanda como
desconocidas hasta probarlas. Es un ejemplo del protocolo, no la transcripción de
un debate real ni una recomendación de negocio.
