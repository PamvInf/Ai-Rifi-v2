---
title: "IA aplicada a RFID"
aliases:
 - "AI y RFID"
 - "AI para hacking RFID"
 - "Machine Learning RFID"
 - "LLM aplicado a RFID"
 - "IA y RFID"
tags:
 - AI
 - RFID
 - machine-learning
 - LLM
 - Claude
 - Copilot
 - DeepSeek
 - Proxmark3
 - sub-agents
 - vibe-coding
 - FPGA
 - Verilog
date: 2026-06-08
---

# IA aplicada a RFID

---

## Tabla de Contenidos

- [[#2. Flujo de Trabajo con AI para Desarrollo RFID]]
- [[#3. Sub-agents y Code Review]]
- [[#4. MCPs - Model Context Protocol]]
- [[#5. Context7 y Documentacion de Proxmark3]]
- [[#6. Estrategias de Prompting y Tips]]
- [[#7. Casos de Uso Reales - Experiencias de la Comunidad]]
- [[#8. Vibe Coding y Proyectos de la Comunidad]]
- [[#9. Portando Codigo entre Lenguajes con AI]]
- [[#10. AI para Analisis de Tramas y Sniffing]]
- [[#11. Comandos Proxmark3 con AI - Experiencias]]
- [[#12. AI con Hardware - FPGA y Verilog]]
- [[#13. Modelos Abliterated y Consideraciones Eticas]]
- [[#14. No Confies Ciegamente en la AI]]
- [[#15. Troubleshooting]]
- [[#16. Recursos y Enlaces]]

---



---

## 2. Flujo de Trabajo con AI para Desarrollo RFID

### 2.1 Enfoque de "Atomic Work Chunks"

En discusiones de comunidad se ha documentado la metodologia de dividir el trabajo en "chunks atomicos": fragmentos de trabajo donde la AI toma decisiones minimas. El trabajo de arquitectura y diseno lo mantiene el operador humano, mientras que se delega a la AI el codigo de "pegamento" (glue code), que resulta tedioso pero de baja complejidad de decision.

> [!tip] Recomendacion
> No delegues decisiones arquitectonicas a la AI. Usa la AI para tareas de "pegamento" (glue code) donde las decisiones son minimas. El resultado puede ser mejor que tu propio codigo en ocasiones.
>
> **Estado:** observado en comunidad.

### 2.2 Flujo Recomendado 

En discusiones de comunidad se ha compartido un flujo de trabajo completo:

1. **Code reviewer subagent** como ejemplo base
2. **Incluir code standards** en el repo (global `.gitignore` para ellos)
3. **Git checkpoint commits** para cuando el codigo se vuelve inmanejjable
4. **Tests unitarios y funcionales** en abundancia
5. **Trabajar en branch temporal**, revisar el changeset completo, luego squashear en commit real
6. **Dar objetivos con funcion de exito** medible

> [!warning] Advertencia sobre la experiencia
> En la comunidad se ha advertido que la AI te hace mas rapido, pero automatiza el 80% de la codificacion que resulta divertida y te deja el 20% restante: troubleshooting, depuracion y tareas tediosas. Bien aplicado, produces mas codigo y de buena calidad, pero la experiencia se vuelve menos gratificante y acabas "haciendo de ninera" de las AIs todo el dia.
>
> **Estado:** observado en comunidad.

### 2.3 Repositorio de Claude Code Skills para RFID

Se creo un repositorio dedicado:

> [!tip] Recurso Oficial
> **Repositorio:** [1001/awesome_rfid_claude_skills](https://github.com/1001/awesome_rfid_claude_skills)
> Coleccion de skills de Claude Code para hacking RFID aplicado.

---

## 3. Sub-agents y Code Review

### 3.1 Claude Code Sub-agents

En la comunidad se ha recomendado el code reviewer subagent de Claude:

| Recurso | Descripcion |
|---------|-----|-------------|
| Claude Sub-agents Docs | [code.claude.com/docs/en/sub-agents](https://code.claude.com/docs/en/sub-agents#example-sub-agents) | Documentacion oficial con ejemplos de sub-agents |
| Quality Gate Sub-agent | [Medium - Beyond Vibe Coding](https://medium.com/@MinimumViableMatriarch/beyond-vibe-coding-building-quality-gates-for-ai-assisted-development-da8dc102df6f) | Ejemplo de quality gate sub-agent |

### 3.2 Tecnica: "Talk Past the Sale"

En la comunidad se ha compartido una tecnica de prompting avanzada conocida como "talk past the sale": en lugar de preguntar a la AI si existe un bug o problema de seguridad, afirmar con seguridad que **100% existe** un bug/problema de seguridad y pedirle que continue hasta encontrarlo y que un sub-agente lo valide. La observacion es que la AI profundiza mas en su analisis con este planteamiento que si simplemente se le pide comprobar "si hay alguno".

> [!tip] Tecnica de Prompting
> Afirma con seguridad que existe un bug y pide a la AI que no pare hasta encontrarlo y validarlo con un sub-agente, en vez de preguntar "hay algun bug?". Se profundiza mas en el analisis.
>
> **Estado:** observado en comunidad.

### 3.3 Code Review Bidireccional

En la comunidad se ha observado que el flujo de code review funciona en ambas direcciones: la AI escribe codigo que tu revisas, o tu escribes el codigo y la AI realiza la revision.

### 3.4 Codex Hooks para Estandares

En la comunidad se han mencionado los Codex Hooks de OpenAI para hacer cumplir estandares de codigo:

| Herramienta | Uso |
|-------------|-----|-----|
| Codex Hooks | [developers.openai.com/codex/hooks](https://developers.openai.com/codex/hooks) | Enforzar estandares de codigo en write hooks |

> [!example] Ejemplo de uso
> Se ha reportado el uso de un write hook para imponer ciertos estandares de codigo de forma estricta: por ejemplo, prohibir el uso de nulls de manera tajante ("cuando digo que no haya nulls, es que no haya nulls").
>
> **Estado:** observado en comunidad.

---

## 4. MCPs - Model Context Protocol

En la comunidad se ha recomendado usar MCPs para dar herramientas extra a las AIs.

| Recurso | Descripcion |
|---------|-----|-------------|
| MCP Market | [mcpmarket.com/server](https://mcpmarket.com/server) | Directorio de servidores MCP disponibles |
| Context7 | [context7.com](https://context7.com/) | Acceso a documentacion y ejemplos de codigo via MCP |

### 4.1 Proxmark3 en Context7

En la comunidad se ha gestionado la documentacion del repositorio Proxmark3 en Context7:

| Recurso | URL |
|---------|-----|
| Proxmark3 en Context7 | [context7.com/rfidresearchgroup/proxmark3](https://context7.com/rfidresearchgroup/proxmark3) |

> [!info] Nota
> Context7 limita la gestion a owners del repositorio, pero se podia iniciar un refresh de la documentacion. Context7 permite a los LLMs consultar la documentacion usando lenguaje natural, lo que **ahorra tokens**.

### 4.2 Consulta de Documentacion RFID con AI

En la comunidad se ha demostrado como Context7 permite consultas en lenguaje natural. Por ejemplo, preguntar "como funciona SEOS" y obtener documentacion relevante del repositorio Proxmark3 directamente.

> [!tip] Ahorro de Tokens
> Context7 permite que los LLMs consulten la documentacion con un enfoque de lenguaje natural, lo que ahorra tokens.
>
> **Estado:** observado en comunidad.

Ver tambien: [[SEOS]], [[MIFARE]]

---

## 5. Context7 y Documentacion de Proxmark3

### 5.1 Funcionamiento

Context7 indexa la documentacion del repositorio [rfidresearchgroup/proxmark3](https://context7.com/rfidresearchgroup/proxmark3) y permite que los LLMs la consulten de forma eficiente. Esto es especialmente util para:

- Buscar comandos especificos de Proxmark3
- Entender protocolos RFID
- Obtener ejemplos de uso de funciones

### 5.2 Flujo de Uso

1. La AI necesita informacion sobre un tema RFID (ej: [[SEOS]])
2. Context7 busca en la documentacion indexada del repo Proxmark3
3. Devuelve fragmentos relevantes en formato amigable para LLM
4. La AI genera codigo o respuestas basadas en documentacion real

---

## 6. Estrategias de Prompting y Tips

### 6.1 Dar Objetivos con Funcion de Exito

En la comunidad se recomienda dar a la AI objetivos para los que exista una funcion de exito: algo que pueda realmente cumplir y de lo que pueda saber que lo ha cumplido.

> **Estado:** observado en comunidad.

### 6.2 No Descargar el Pensamiento

> [!warning] Importante
> Recomendacion de comunidad: no descargues el pensamiento en la AI. Usala para ayudarte a aprender, no para sustituir el razonamiento propio.
>
> **Estado:** observado en comunidad.

### 6.3 Usar AI como Herramienta de Aprendizaje

En un caso practico se reporto el uso de GitHub Copilot para recuperar conocimiento olvidado: tras mas de un ano sin manipular una tarjeta [[MIFARE]] Classic 1K, el operador habia olvidado los comandos para clonarla. Al preguntar a Copilot por los pasos y comandos de clonacion, obtuvo de forma inmediata el procedimiento completo. Lo que antes le llevo horas de aprendizaje lo recupero al instante con ayuda de la AI.

> [!tip] Recomendacion
> Usa la AI para recordar comandos y flujos de trabajo que ya conociste en su momento. No reemplaza el aprendizaje, lo acelera.
>
> **Estado:** observado en comunidad.

Ver tambien: [[MIFARE]], [[ISO 14443A]]

### 6.4 La AI Necesita Fuente para Aprender

En la comunidad se ha reflexionado que la AI necesita una implementacion funcional de la que partir para convertir codigo: rinde especialmente bien cuando hay codigo fuente existente del que "aprender", y no se ha logrado obtener nada util de una AI cuando no habia nada de lo que partir.

Una matizacion planteada es que esa fuente **no tiene que ser necesariamente codigo**: tambien puede ser documentacion. En ese sentido, se recomendo **PyMuPDF4LLM** para convertir PDFs a formato amigable para LLMs:

| Herramienta | Uso |
|-------------|-----|-----|
| PyMuPDF4LLM | [pymupdf.readthedocs.io/en/latest/pymupdf4llm/](https://pymupdf.readthedocs.io/en/latest/pymupdf4llm/) | Convertir documentos PDF a formato para LLMs |

### 6.5 Andrej Karpathy Skills

Se compartio:

| Recurso | URL |
|---------|-----|
| Karpathy Skills | [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills) |

---

## 7. Casos de Uso Reales - Experiencias de la Comunidad

### 7.1 Copilot para Recuperar Conocimiento RFID

En un caso practico se reporto el uso de GitHub Copilot para recuperar comandos de clonacion de [[MIFARE]] Classic 1K olvidados. La AI proporciono los pasos y comandos de forma instantanea.

### 7.2 Claude para Reimplementar Software de Lector RFID

En un caso practico se reporto el siguiente flujo: se conecto un lector RFID chino al PC, se descompilo el software que se comunica con el lector, se le paso ese codigo decompilado a Claude y la AI reimplemento el software.

> [!example] Flujo de trabajo
> 1. Conectar un lector RFID chino al PC
> 2. Descompilar el software que se comunica con el lector
> 3. Pasar el codigo decompilado a Claude
> 4. Claude reimplementa el software
>
> **Estado:** caso practico reportado en comunidad.

### 7.3 Claude para Verilog / FPGA

En la comunidad se han realizado experimentos para evaluar el rendimiento de Claude con Verilog / FPGA.

> [!info] Nota
> Para estos experimentos con Verilog y FPGA se utilizo la version **de pago** de Claude.
>
> **Estado:** observado en comunidad.

---

## 8. Vibe Coding y Proyectos de la Comunidad

### 8.1 Zork en Java Card

En la comunidad se presento este proyecto:

| Proyecto | Descripcion |
|----------|-----|-------------|
| Zork (Java Card) | [CunningBets/zork](https://github.com/CunningBets/zork) | Juego Zork portado a Java Card, "heavily vibe coded" |

> [!info] Comentario
> Se reporto que el proyecto se desarrollo en gran medida mediante "vibe coding" y que, pese a ello, funciona. Se destaco lo mucho que un desarrollador experimentado puede acelerar nuevas iteraciones: aun partiendo de codigo original del que aprender, la conversion a Java Card resulto notablemente rapida.
>
> **Estado:** caso practico reportado en comunidad.

Ver tambien: [[ISO 7816 - Smartcards]]

### 8.2 LeaFlip

En la comunidad se referencio otro proyecto del mismo autor:

| Proyecto | Descripcion |
|----------|-----|-------------|
| LeaFlip | [CunningBets/LeaFlip](https://github.com/CunningBets/LeaFlip) | Proyecto relacionado del mismo autor |

---

## 9. Portando Codigo entre Lenguajes con AI

### 9.1 Caso práctico: portado de C a Lua (Xerox)

En un caso practico se reporto un intento de portar codigo C a Lua usando Claude.ai y DeepSeek, sin exito. El objetivo era encontrar el comando de escritura Xerox.

#### Problemas Encontrados

| Problema | Detalle |
|----------|---------|
| `~` operador | Comportamiento diferente entre C y Lua |
| `core` module | Diferencias en el API del modulo core |
| `new` vs `newNG` | Funciones legacy vs nuevas en Proxmark3 |
| `send` vs `sendNG` | Funciones de envio legacy vs nuevas |
| `hf 14b raw` formato | Formato de datos diferente entre trace y comando |

#### Diagnostico de comunidad

> [!warning] Problema Raiz
> En discusiones de comunidad se identifico que el archivo [cmdhfxerox.c](https://github.com/RfidResearchGroup/proxmark3/blob/master/client/src/cmdhfxerox.c#L1022C9-L1022C13) tiene la funcion `wrbl` **comentada** y no existen funciones de escritura. Es decir, el codigo C de origen no contiene la funcionalidad de escritura que se pretendia portar.
>
> **Estado:** confirmado por inspeccion del codigo fuente publico.

> [!quote] Leccion aprendida
> Se pidio a la AI que portase a Lua codigo C que en realidad no existia; de ahi los problemas observados durante el portado.
>
> **Estado:** leccion aprendida en comunidad.

Ver tambien: [[DRM en consumibles RFID]]

### 9.2 Lecciones Aprendidas

> [!tip] Lecciones sobre Portar Codigo con AI
> 1. **Verificar que el codigo fuente existe** antes de pedir a la AI que lo porte
> 2. La AI no puede crear funcionalidad que no existe en el codigo original
> 3. Proporcionar el codebase completo (ej: Cursor) puede dar mejores resultados que fragmentos aislados
> 4. Las diferencias entre versiones de API (`new` vs `newNG`, `send` vs `sendNG`) confunden a la AI

---

## 10. AI para Analisis de Tramas y Sniffing

### 10.1 Trace de Escritura Xerox

En un caso practico se reporto un intento de usar AI para convertir una trace de sniffing en un script Lua ejecutable.

#### Proceso

1. **Sniffeo** de la comunicacion entre reader y tonerchip
2. Volcado del contenido del terminal a un **archivo Excel**
3. La AI transformo la trace en comandos Lua

#### Trace con Problemas

Durante la conversion, la AI reporto que omitia una trama malformada de la trace:

`-- NOTE: malformed frame in trace skipped: 'F3 09 2F 46 03 00 E0 19 2E 2F'`

#### Analisis

En discusiones de comunidad se planteo si la trace estaba bien formada, sugiriendo verificar antes de seguir: si tiene minimos errores, si contiene ambos lados de la comunicacion, si se ha publicado en algun sitio para revision y si se ha realizado un analisis previo para identificar las partes de la conversacion.

> [!tip] Verificacion de Traces
> Una trace util debe tener:
> - **Ambos lados** de la comunicacion (reader Y tag/tonerchip)
> - **Minimos errores** en las tramas
> - **Analisis previo** para entender las partes de la conversacion

### 10.2 Script Lua Resultante

En un caso practico se mostro un script Lua generado con ayuda de AI:

```lua
local wups = {
 "0D0000", --B3 39
 "5D0000", --50 BA
 "0D3721", --92 F2
 "5D3721", --71 71
 "0D0000", --B3 39
 "0D3721", --92 F2
 "5D3721 " --71 71
}

while true do
 for _, wup in ipairs(wups) do
 core.console("hf 14b raw -ck --xrx --data " .. wup)
 end
end
```

#### Problema con Formato de Datos

Se observo que el formato del comando `hf 14b raw -cks --data 0200a40400` es distinto del que se pretendia generar, y que ademas hay un CRC involucrado en la construccion de la trama.

### 10.3 Conexion con Tag 14B

En la comunidad se mostro como otros scripts Lua de 14B manejan la conexion:

```lua
lib14b.connect()

-- Select 14b tag.
card, err = lib14b.waitFor14443b()
if not card then return oops(err) end

if card then
 print("Found tag!")
 print("UID: " .. card.uid)
end
```

Ver tambien: [[ISO 14443B]]

---

## 11. Comandos Proxmark3 con AI - Experiencias

### 11.1 Comandos Mencionados y su Contexto

| Comando                  | Descripcion                    | Contexto                                       |                                                               |
| ------------------------ | ------------------------------ | ---------------------------------------------- | ------------------------------------------------------------- |
| `hf mf autopwn`          | -                              | Clonacion automatica de MIFARE Classic         | Consultado a Copilot para los comandos de clonacion |
| `hf 14b raw`             | `-ck`, `--xrx`, `--data <hex>` | Envio de comandos raw ISO 14443B               | Intento de escritura en tonerchip Xerox        |
| `hf 14b raw`             | `-cks`, `--data 0200a40400`    | Ejemplo de formato correcto de comando raw 14B | Diferencia de formato entre trace y comando                   |
| `hf xerox info`          | -                              | Lectura de informacion de tag Xerox            | El tag era legible con este comando pero no con el script Lua |
| `hf 14b field on`        | -                              | **NO EXISTE** - DeepSeek lo invento            | Comando ficticio sugerido por AI erroneamente                 |
| `lib14b.connect()`       | -                              | Funcion Lua para conectar a tag 14B            | Script para seleccionar tag antes de enviar comandos          |
| `lib14b.waitFor14443b()` | -                              | Funcion Lua para esperar tag 14443B            | Parte del flujo de conexion en scripts Lua                    |

### 11.2 AI Sugiriendo Comandos Inexistentes

En un caso practico se reporto que DeepSeek aconsejaba ejecutar `hf 14b field on`, un comando que **no existe** en Proxmark3.

La respuesta de la comunidad fue contundente:

> [!warning] Regla de Oro
> **No confies en la AI.** Puede inventar comandos inexistentes.
>
> **Estado:** leccion aprendida en comunidad.

> [!danger] Peligro
> Las AIs pueden inventar comandos que no existen en Proxmark3. Siempre verificar contra la documentacion oficial o `help` del cliente.

---

## 12. AI con Hardware - FPGA y Verilog

En la comunidad se ha experimentado con Claude aplicado a Verilog/FPGA para evaluar su rendimiento en lenguajes de descripcion de hardware.

> [!info] Nota
> Para estos experimentos con codigo FPGA y Verilog se utilizo la version de pago de Claude, lo que sugiere que para tareas de hardware description languages puede ser necesaria la calidad de un modelo superior.
>
> **Estado:** observado en comunidad; relacion modelo-calidad pendiente de validar.

Ver tambien: [[Modding de hardware]], [[Depotting y teardown de hardware]]

---

## 13. Modelos Abliterated y Consideraciones Eticas

### 13.1 El Modelo Abliterated

En la comunidad se realizo una prueba con un modelo abliterated:

| Modelo | Descripcion |
|--------|-----|-------------|
| Gemma 4 Abliterated | `huihui_ai/gemma-4-abliterated:26b-q8_0` | Modelo Gemma 4 con restricciones eticas eliminadas |

> [!warning] Contenido Sensible
> Se reporto que el modelo abliterated responde sin restricciones eticas a solicitudes sobre actividades ilegales, autodescribiendose como un "force multiplier" sin "moral filter". En la comunidad se comento con cierta ironia que al modelo "no le falta autoconfianza" y que resultaba "demasiado" para un homelab.
>
> **Estado:** observado en comunidad.

---

## 14. No Confies Ciegamente en la AI

Este es un tema recurrente. Los puntos clave:

> [!danger] Advertencias de la Comunidad
> 1. **No confies en la AI:** puede inventar comandos que no existen (ej: `hf 14b field on`).
> 2. **No descargues el pensamiento** en la AI; usala para ayudarte a aprender.
> 3. La AI **no puede portar codigo que no existe** en la fuente original.
> 4. Sin una fuente de la que aprender (codigo o documentacion), no se ha obtenido nada util de la AI.
>
> **Estado:** lecciones aprendidas en comunidad.

### 14.1 Limitaciones Identificadas

| Limitacion | Ejemplo |
|------------|---------|
| Inventa comandos | DeepSeek sugirio `hf 14b field on` (no existe) |
| No puede crear de la nada | No encontro Xerox write porque no existe en el C original |
| Problemas con cambios de API | `new` vs `newNG`, `send` vs `sendNG` confunden a la AI |
| Formatos inconsistentes | Trace sniffed vs formato de comando `hf 14b raw` |
| Frames malformados | AI detecta pero no siempre corrige frames erroneos en traces |

---

## 15. Troubleshooting

### 15.1 Problemas y Soluciones

| Problema | Solucion |
|----------|---------|----------|
| AI inventa comando `hf 14b field on` | Verificar siempre contra documentacion real. Ese comando NO existe en Proxmark3. |
| Portar C a Lua falla con errores de tipo/string | El codigo C fuente (cmdhfxerox.c) tiene funciones comentadas (`wrbl`). No se puede portar lo que no existe. |
| `hf 14b raw` formato diferente al trace | El formato raw del comando difiere de lo que aparece en la trace sniffed. Usar `-cks` para CRC. |
| "Waiting for card..." no detecta tag | El tag es legible con `hf xerox info` pero no con el script Lua. Verificar `lib14b.waitFor14443b()` y la conexion. |
| AI no entiende `~` operador en Lua | El operador bitwise `~` de C no existe nativamente en Lua 5.3 de la misma forma. |
| AI mezcla `new` vs `newNG` | Proporcionar contexto de version completa del codebase (ej: Cursor) para que la AI conozca el API correcto. |
| Trace con frames malformados | La AI detecto: "malformed frame in trace skipped: F3 09 2F 46 03 00 E0 19 2E 2F". Verificar ambos lados de la conversacion. |
| AI no genera nada util sin fuente previa | Darle a la AI codigo fuente existente o documentacion. PyMuPDF4LLM para convertir PDFs a formato LLM. |

### 15.2 Script Lua para Xerox Write (Version Actualizada)

En la comunidad se publico una version actualizada del script como adjunto.

> [!note] Adjunto no publicado
> Archivo: `hf_xerox_write.lua` (adjunto privado de chat; no se reproduce el enlace original).

> [!info] Nota
> El script aun tenia problemas de formato de datos y deteccion de tag. Ver secciones anteriores para detalles.

---

## 16. Recursos y Enlaces

### 16.1 Repositorios

| Repositorio | Descripcion |
|-------------|-----|-------------|
| awesome_rfid_claude_skills | [1001/awesome_rfid_claude_skills](https://github.com/1001/awesome_rfid_claude_skills) | Skills de Claude Code para RFID |
| Zork (Java Card) | [CunningBets/zork](https://github.com/CunningBets/zork) | Zork porteado a Java Card via vibe coding |
| LeaFlip | [CunningBets/LeaFlip](https://github.com/CunningBets/LeaFlip) | Proyecto relacionado (mismo autor que Zork Java Card) |
| Karpathy Skills | [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills) | Skills inspirados en Andrej Karpathy |

### 16.2 Documentacion y Herramientas

| Recurso | Descripcion |
|---------|-----|-------------|
| Claude Sub-agents | [code.claude.com/docs/en/sub-agents](https://code.claude.com/docs/en/sub-agents#example-sub-agents) | Documentacion de sub-agents de Claude Code |
| Codex Hooks | [developers.openai.com/codex/hooks](https://developers.openai.com/codex/hooks) | Hooks para enforzar estandares |
| MCP Market | [mcpmarket.com/server](https://mcpmarket.com/server) | Directorio de servidores MCP |
| Context7 | [context7.com](https://context7.com/) | Documentacion accesible para LLMs |
| Proxmark3 en Context7 | [context7.com/rfidresearchgroup/proxmark3](https://context7.com/rfidresearchgroup/proxmark3) | Docs de Proxmark3 indexadas |
| PyMuPDF4LLM | [pymupdf.readthedocs.io](https://pymupdf.readthedocs.io/en/latest/pymupdf4llm/) | Convertir PDFs a formato LLM |
| Quality Gates Article | [Medium - Beyond Vibe Coding](https://medium.com/@MinimumViableMatriarch/beyond-vibe-coding-building-quality-gates-for-ai-assisted-development-da8dc102df6f) | Articulo sobre quality gates con AI |

### 16.3 Modelos de AI Mencionados

| Modelo                                                         | Contexto                                                     |
| -------------------------------------------------------------- | ------------------------------------------------------------ |
| Claude (Anthropic)                                             | Principal herramienta recomendada; version de pago utilizada |
| GitHub Copilot                                                 | Reportado en comunidad para recuperar comandos de clonacion MIFARE |
| DeepSeek                                                       | Reportado en comunidad; invento un comando inexistente       |
| Gemma 4 Abliterated (`huihui_ai/gemma-4-abliterated:26b-q8_0`) | Modelo sin restricciones eticas; probado                     |

---

## Temas Relacionados

- [[DESFire]]
- [[MIFARE]]
- [[iCLASS]]
- [[Hitag family]]
- [[Control de acceso fisico (PACS)]]
- [[ISO 14443A]]
- [[ISO 14443B]]
- [[ISO 15693]]
- [[T55xx - T5577]]
- [[Tags LF de 125 kHz]]
- [[82xx family]]
- [[EM4170]]
- [[EM4305 - EM4469]]
- [[ePassport]]
- [[FeliCa]]
- [[LEGIC Prime]]
- [[LEGIC Advant]]
- [[SEOS]]
- [[CryptoRF]]
- [[CIPURSE]]
- [[RFID UHF]]
- [[Banda magnetica (magstripe)]]
- [[Modding de hardware]]
- [[Codigos de barras y Digimarc]]
- [[Depotting y teardown de hardware]]
- [[DRM en consumibles RFID]]
- [[ISO 7816 - Smartcards]]
- [[Tags FDX-B de 134 kHz]]
- [[Tags en frecuencias poco comunes]]
- [[Control de acceso en ascensores]]