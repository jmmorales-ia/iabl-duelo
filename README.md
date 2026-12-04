# Duelo IA · by IA Business Lab

**Haz que Claude defienda su respuesta frente a ChatGPT.** Claude escribe la respuesta, un modelo
de OpenAI la ataca y Claude mantiene lo que aguanta, corrige lo que no y te entrega la versión final
con un registro de qué ha cambiado y por qué.

Di **"duelo con ChatGPT"** o escribe `/duelo`. Hasta tres rondas, dos modelos reales y un registro
claro de cada afirmación que se ha puesto en duda.

Pensado para quien vende con IA: pon a prueba tu **oferta**, tu **precio**, tu **copy**, tu
**propuesta** a un cliente o tu **diagnóstico** de un negocio antes de que lo haga el mercado.

> "ChatGPT" es el nombre fácil: el crítico funciona con la **API de OpenAI**, no con tu app ni tu
> suscripción de ChatGPT. Claude Code defiende y escribe la síntesis final. No hay un juez neutral
> ni garantía de que el resultado sea correcto.

## Instalación

Pega esto en Claude Code:

```text
https://github.com/jmmorales-ia/iabl-duelo

Instala esta skill y confirma que /duelo está disponible. No lances todavía ningún duelo de pago.
```

O instálala a mano:

```bash
git clone https://github.com/jmmorales-ia/iabl-duelo.git
mkdir -p ~/.claude/skills
cp -R iabl-duelo/skills/duelo ~/.claude/skills/duelo
```

Para instalarla solo en un proyecto, copia `skills/duelo` en el `.claude/skills/` de ese proyecto.

O como plugin de Claude Code:

```text
/plugin marketplace add jmmorales-ia/iabl-duelo
/plugin install iabl-duelo@iabl-duelo
```

Como plugin se usa `/iabl-duelo:duelo`; copiada como skill, `/duelo`.

Requisitos: **Claude Code y Python 3.9 o superior**. El script usa solo la librería estándar de
Python; no hay que instalar nada con pip.

## Conecta el crítico

Configura `OPENAI_API_KEY` de forma segura en el entorno desde el que lanzas Claude Code (tu gestor
de secretos o la configuración de tu terminal). No pegues la key en el chat ni la subas a ningún
repositorio. No hace falta API key de Anthropic: tu sesión de Claude Code es el defensor.

El crítico por defecto es `gpt-6-astra`. Para usar otro modelo de la Responses API disponible en tu
cuenta, define `DUELO_OPENAI_MODEL` o pasa `--modelo` a `/duelo` (o `--model` al script).

La skill es gratis (licencia MIT). El uso de Claude Code y el de la
[API de OpenAI](https://openai.com/api/pricing/) se facturan en sus respectivos planes. Una partida
normal hace hasta tres llamadas al crítico; `--rapido` hace una.

## Cómo se usa

```text
/duelo
/duelo --rapido
/duelo --manual --rapido
/duelo --precio ¿Subo mi mentoría de 500 € a 700 € al mes?
/duelo --oferta Agente de WhatsApp para clínicas dentales a 297 €/mes
/duelo --copy (y pegas el guion del reel)
Duelo con ChatGPT.
Pon esto a prueba.
```

| Modo | Para qué | Qué ataca el crítico |
|---|---|---|
| `--oferta` | Oferta de servicio o producto de IA | Cliente concreto, dolor real, promesa creíble, diferenciación |
| `--precio` | Precio o subida de precio | Cuentas, umbral de rentabilidad, retención, capacidad |
| `--copy` | Post, reel, email, landing | Gancho, claridad, objeciones, llamada a la acción |
| `--propuesta` | Propuesta para un cliente | Alcance, plazos, riesgos, ROI comprobable |
| `--diagnostico` | Diagnóstico de un negocio | Supuestos sin datos, prioridades, falsos quick wins |

1. **Preparar.** Claude recoge la tarea, la respuesta, el contexto relevante y las afirmaciones
   clave en un paquete.
2. **Atacar.** El crítico de OpenAI señala puntos débiles, contraejemplos, pruebas que faltan y
   condiciones que cambiarían la respuesta.
3. **Defender y corregir.** Claude responde a cada objeción, actualiza la respuesta y pasa el
   debate a la siguiente ronda.
4. **Resultado.** Recibes la respuesta revisada y un registro de afirmaciones: **mantenida**,
   **corregida**, **descartada** o **sin resolver**, con IDs estables para que se vea qué se ha
   concedido.

Claude hace la síntesis final y puede quedar desacuerdo sin resolver. El debate sirve para sacar
puntos débiles; no es una verificación independiente de cada dato.

Sin API key puedes usar el **modo manual**: pegas el paquete en ChatGPT (o el modelo que quieras) y
traes su respuesta real a Claude. La skill lo marca como manual y nunca se inventa la participación
del otro modelo.

## Qué se envía y qué se guarda

El script envía solo el paquete preparado y las instrucciones del crítico a
`https://api.openai.com/v1/responses`. No sube el repositorio ni la conversación entera. Revisa el
paquete antes de usar información sensible.

Las peticiones van con `store: false`, que desactiva el almacenamiento de estado de la Responses
API pero no garantiza retención cero. El crítico no recibe herramientas. Cada llamada hace una sola
petición, sin reintentos automáticos, con un límite de entrada de 128 KiB (y 100 000 caracteres) y
8192 tokens de salida por defecto (ampliable a 32 768 con `--max-output-tokens`).

Las partidas se guardan en local en `.duelo/`, que este repositorio ignora. No subas paquetes ni
respuestas reales a git.

## Comprobaciones sin conexión

Desde el repositorio clonado:

```bash
python3 skills/duelo/scripts/duelo.py check
mkdir -p .duelo
python3 skills/duelo/scripts/duelo.py critique \
  --packet examples/precio-mentoria.packet.json \
  --output .duelo/ejemplo.request.json --dry-run
python3 -m unittest discover -s tests -v
```

El paquete de ejemplo es ilustrativo, no un duelo real. El `--dry-run` prepara la petición sin
contactar con OpenAI. `check` también funciona sin conexión y sale con código 1 si no hay API key.

La integración continua ejecuta los tests sin conexión en Python 3.12, 3.13 y 3.14, sin credenciales.

## Créditos y licencia

Versión en español adaptada para IA Business Lab por **Jose Manuel Morales**
([@jmmorales.ia](https://www.instagram.com/jmmorales.ia/)): traducción completa, crítico orientado a
negocio hispanohablante y modos de oferta, precio, copy, propuesta y diagnóstico.

Basado en [duel-skill](https://github.com/Jakeschincariol/duel-skill) de Jake Schincariol.
Licencia [MIT](LICENSE).
