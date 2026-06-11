# Ai-Rifi — Bóveda de conocimiento RFID / NFC / Proxmark

![¿Problemas con Proxmark?](askme.png)

## ¿Qué es esto?

Quería aprender **Proxmark, RFID y NFC**.

Problema: no tenía mucha idea.

Segundo problema: cuando preguntas a una IA sobre estos temas, muchas veces acabas con teoría genérica, respuestas excesivamente conservadoras o información sin el contexto que realmente necesitas para investigar.

Así que hice lo que suelo hacer cuando quiero aprender algo de verdad: ir donde está el conocimiento.

Foros, comunidades, artículos, repositorios, documentación, investigaciones, charlas y cientos de discusiones técnicas repartidas por Internet.

De todo eso fui sacando apuntes.

Con el tiempo esos apuntes acabaron convirtiéndose en **Ai-Rifi**, una bóveda de conocimiento compatible con **Obsidian** sobre **RFID, NFC, Proxmark3, sistemas de control de acceso y análisis de credenciales**.

No pretende ser una guía definitiva.

Pretende ser una base de conocimiento útil.

---

## ¿Para qué sirve?

La idea es muy sencilla:

En lugar de preguntarle a una IA que solo conoce conocimiento general, darle una base documental con contexto técnico real para que pueda razonar sobre estos temas.

Es decir, usar esta bóveda como memoria para un agente o asistente IA que pueda responder con información estructurada en lugar de obligarte a buscar durante horas entre hilos, chats, documentación y repositorios.

También puede utilizarse simplemente como una wiki personal o una colección de apuntes navegable mediante Obsidian.

---

## ¿De dónde sale la información?

Esta bóveda es una **síntesis de apuntes personales** construida a partir de múltiples fuentes, entre ellas:

* documentación pública
* repositorios open source
* artículos técnicos
* investigaciones
* charlas
* experiencias de laboratorio
* discusiones técnicas de la comunidad

En muchos casos se incluyen observaciones, hipótesis o experiencias compartidas por investigadores y miembros de la comunidad cuando aportan valor técnico. Cuando algo no está respaldado por documentación oficial debe entenderse como una observación o hipótesis pendiente de validación, no como una verdad absoluta.

El objetivo no es apropiarse del trabajo de nadie, sino organizar conocimiento extremadamente disperso para facilitar su estudio.

---

## Contenido

Actualmente incluye más de 45 notas interconectadas sobre, entre otros temas:

* **LF (125/134 kHz)**: EM4305/EM4469, EM4170, T55xx/T5577, Hitag, FDX-B, tags de animales y tags en frecuencias poco comunes.
* **HF / NFC (13.56 MHz)**: ISO 14443A/B, ISO 15693, MIFARE, DESFire, Ultralight/NTAG, FeliCa, LEGIC Prime/Advant, iCLASS, SEOS, CIPURSE, CryptoRF y Fudan.
* **Smartcards y pagos**: ISO 7816, EMV, ePassport, PIV y banda magnética.
* **Control de acceso físico (PACS)**: lectores, credenciales, Wiegand, OSDP, ascensores, hoteles, transporte público y automoción.
* **Hardware**: depotting, teardown, modding, ingeniería inversa y análisis de dispositivos RFID.
* **Otros**: DRM en consumibles (Xiaomi, Dymo, Bambu), UHF, Digimarc e IA aplicada a RFID.

---

## Cómo usarla

### Como bóveda de Obsidian

Abre esta carpeta como un **Vault** y navega mediante los enlaces `[[...]]`.

### Como base de conocimiento para una IA

Indexa esta carpeta en tu agente o sistema RAG favorito y úsala como memoria documental.

La experiencia mejora muchísimo cuando la IA dispone de contexto específico en lugar de depender únicamente de su conocimiento general.

---

## Nota sobre el contenido

Estos apuntes se han revisado y depurado antes de publicarse para que aporten **valor técnico sin riesgo innecesario**. En la revisión se ha priorizado:

- **Quitar metodologías peligrosas**: cualquier contenido que pudiera leerse como un "paso a paso" para acceder, clonar o defraudar un sistema ajeno se ha reescrito como **análisis de la debilidad** (el porqué de un fallo de seguridad), no como instrucciones operativas.
- **Eliminar identificadores y datos concretos**: se han retirado o generalizado UIDs, números de tarjeta, claves no genéricas, volcados completos y cualquier dato que pudiera corresponder a una credencial, dispositivo, instalación o persona reales.
- **Conservar solo lo útil**: comandos, formatos, protocolos, hipótesis y lecciones técnicas se mantienen; las herramientas, repositorios, papers y charlas públicas se citan como crédito a su trabajo.

El objetivo es que esto sea material **educativo y de investigación en seguridad**, no una guía para causar daño. Si detectas algo que debería corregirse o generalizarse, abre un *issue*.

## Aviso legal

Este proyecto se publica **exclusivamente con fines educativos, de investigación en seguridad y documentación técnica**. Su objetivo es ayudar a entender cómo funcionan las tecnologías RFID/NFC y sus implicaciones de seguridad.

- La información se ofrece "tal cual", sin garantía de exactitud; muchas afirmaciones son observaciones o hipótesis **pendientes de validación**, no verdades absolutas.
- El uso de estas técnicas debe limitarse a **sistemas, dispositivos y credenciales propios, o sobre los que se tenga autorización expresa** (por ejemplo, una auditoría consentida). Acceder, clonar, modificar o defraudar sistemas ajenos sin permiso es **ilegal** en la mayoría de jurisdicciones.
- El autor y los colaboradores **no se hacen responsables** del uso indebido de este material; cumplir la legislación aplicable es responsabilidad de quien lo utilice.
- Este repositorio **no incluye de forma intencionada** secretos, credenciales reales ni instrucciones operativas para cometer delitos; cualquier dato técnico se ofrece para su análisis y comprensión.

Las contribuciones y revisiones (correcciones, mejoras o mejor atribución) son bienvenidas.
