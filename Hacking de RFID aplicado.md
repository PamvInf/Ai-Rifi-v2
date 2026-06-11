---
title: "Hacking de RFID aplicado"
aliases:
 - Hacking RFID Aplicado
 - Applied RFID Hacking Channel
 - "#applied-rfid-hacking"
tags:
 - RFID
 - hacking
 - applied
 - Proxmark3
 - MIFARE
 - LF
 - HF
 - NFC
 - Wiegand
 - ESPKey
 - Chameleon
 - FlipperZero
 - magic-tags
 - iClass
 - t55xx
 - ISO15693
date: 2026-06-08
---

# Hacking de RFID aplicado

> **Temas**: Hacking aplicado de sistemas RFID/NFC en entornos reales -- lectores, tarjetas, bypasses, hardware, herramientas.

> [!warning] Uso responsable
> Esta nota documenta investigación de seguridad, análisis técnico y modelos de amenaza sobre sistemas RFID/NFC/PACS. Úsala solo en laboratorio, hardware propio o entornos con autorización explícita. No debe aplicarse sobre sistemas ajenos, activos o en producción.

---

## Tabla de Contenidos

- [[#1. NFC Relay Attack contra Vehiculos (modelo de amenaza)]]
- [[#13. Saflok/Unsaflok Hotel Lock Hack]]
- [[#14. Turnstiles from a Hacker's Perspective]]
- [[#15. Magspoof y RedSpoof]]
- [[#16. Superchip en Herramientas (Implant)]]
- [[#17. Bypass EMP contra Lectores LF/HF]]
- [[#18. COGES / libmikai - Sistema Cashless Roto]]
- [[#19. Hotel Vingcard - Ultralight EV1]]
- [[#20. ISO 15693 SLIX - Clonacion de Stickers]]
- [[#21. E-Scooters Teverun NFC Reader]]
- [[#22. RFID Filamento 3D - Creality y DRM]]
- [[#23. Bus Pirate - Identificacion de Chips]]
- [[#24. HID iCLASS SE Reader - Legacy Credentials y Origo]]
- [[#25. Samsung SHP-DS705 Door Lock]]
- [[#26. MIFARE Ultralight EV1 - Tearoff Counter Reset]]
- [[#27. Chameleon Ultra - Problemas de Clonacion y Rolling Codes]]
- [[#28. Casino RFID Pentest - Fichas y Cartas]]
- [[#29. Hacking Chameleon Ultra Firmware]]
- [[#30. LF Keyfob Tracking con Proxmark3/BladeRF]]
- [[#31. Proxmark3 como Dispositivo 24/7]]
- [[#32. MIFARE Classic 1K Vulnerability Talk (THOTCON)]]
- [[#33. Toies to Life - Skylanders y Tonies]]
- [[#34. Betech LF Locks (India)]]
- [[#35. ISO 14443 Relay Attack con ESP32]]
- [[#36. Bluetooth BLE Access Control (Kindoo)]]
- [[#37. MIFARE Classic Value Block Manipulation]]
- [[#38. Aptos Coreanos - MIFARE Classic con Rolling Code]]
- [[#39. Recopilacion de Charlas y Recursos]]
- [[#Troubleshooting]]
- [[#Tabla de Comandos Proxmark3]]
- [[#Tabla de Herramientas y Hardware]]

---

## 1. NFC Relay Attack contra Vehiculos (modelo de amenaza)

**Hardware mencionado**: Proxmark3 RDV4 con Blueshark (antena de largo alcance).

> [!warning] Uso responsable
> Analisis de seguridad; solo sobre sistemas propios o con autorizacion.

> [!info] Modelo de amenaza
- Los ataques de relay NFC contra el desbloqueo de vehiculos Tesla son una vulnerabilidad conocida y documentada publicamente: el atacante retransmite la comunicacion NFC entre la credencial legitima y el lector del vehiculo a distancia.
- Investigacion publicada de referencia: ver el paper publico sobre NFC relay en Tesla (seccion [[#39. Recopilacion de Charlas y Recursos]]).
- Esta nota describe el modelo de amenaza a alto nivel, no un procedimiento operativo.

**Crosslinks**: [[Proxmark3 RDV4]], [[Blueshark]], [[NFC Relay]], [[Tesla]], [[Vehicle Hacking]]

---

## 13. Saflok/Unsaflok Hotel Lock Hack

**Referencia**: [Wired - Saflok Hotel Lock Unsaflok (Mar 2024)](https://www.wired.com/story/saflok-hotel-lock-unsaflok-hack-technique/)

> [!warning] Uso responsable
> Analisis de seguridad; solo sobre sistemas propios o con autorizacion.

> [!info] Modelo de amenaza
- "Unsaflok" es una vulnerabilidad publicada (investigadores de seguridad, 2024) que afecta al sistema de cerraduras de hotel Saflok. La investigacion se divulgo de forma coordinada y esta documentada publicamente (ver referencia Wired).
- A alto nivel, la familia de cerraduras derivaba credenciales a partir de datos almacenados en la propia tarjeta, lo que constituye la clase de debilidad descrita por los investigadores. Esta nota no incluye el procedimiento de derivacion.
- Un patron de debilidad similar se ha descrito en otras cerraduras de la misma clase.
- **Mitigacion**: el fabricante (Dormakaba) publico actualizaciones de firmware/credenciales para remediar la vulnerabilidad; los operadores deben aplicar el parche.

**Crosslinks**: [[Hotel Locks]], [[Saflok]], [[Unsaflok]], [[MIFARE Classic]]

---

## 14. Turnstiles from a Hacker's Perspective

**Autor**: Felipe Sanches (PrideSec)

**Contenido**: Investigacion sobre torniquetes desde la perspectiva de un hacker.

- Implants fisicos en torniquetes.
- Replay attacks.
- Intro al protocolo Wiegand.
- Funciono en la mayoria de cerraduras electronicas de las empresas testeadas.

**Recursos**:
- Video: https://youtu.be/8Vf2-uK5o0E
- Blog: https://blog.pridesec.com.br/en/turnstiles-from-a-hacker-perspective-part-2/

**Crosslinks**: [[Turnstiles]], [[Wiegand]], [[Replay Attack]], [[Physical Implants]]

---

## 15. Magspoof y RedSpoof

**Magspoof** (Samy Kamkar):
- Repo: https://github.com/samyk/magspoof
- Emulacion de tarjetas magneticas via campo electromagnetico.

**RedSpoof**:
- Repo: https://github.com/devBioS/RedSpoof
- Alternativa documentada en la comunidad.

**Crosslinks**: [[Magspoof]], [[Magstripe]], [[Hardware Hacking]]

---

## 16. Superchip en Herramientas (Implant)



**Contexto**: Video mostrando un lector RFID abriendo con un destornillador que tiene un **superchip (implant)** pegado.

- Se identifico un chip implant pegado a lo largo del eje del destornillador.
- En discusiones de comunidad se ha observado que con un Proxmark3 se puede sniffear la clave criptografica del sistema sin costo adicional, en lugar de pagar por ella.

**Crosslinks**: [[Implants]], [[Superchip]], [[Proxmark3]]

---

## 17. Bypass EMP contra Lectores LF/HF


> [!warning] Uso responsable
> Analisis de seguridad; solo sobre sistemas propios o con autorizacion.

**Modelo de amenaza**: Se ha reportado en la comunidad un dispositivo de inyeccion EMP capaz de afectar a una proporcion alta de lectores LF y a parte de los HF (teclados de alarma, lectores RFID y cerraduras de huella dactilar). Se documenta aqui como hallazgo / clase de amenaza, sin parametros operativos de potencia o frecuencia.

**Caracterizacion de alto nivel**:
- Costo estimado: ~$50 USD en componentes.
- Observado en pruebas del investigador contra hardware como **iCLASS SE** (HID).
- Hipotesis de funcionamiento: el pulso de fault-injection induce un comportamiento anomalo del lector (p. ej. reuso de estado tras un reinicio).

> [!warning] Defensa e implicaciones
- La proteccion EMP nativa de muchos lectores no es completa frente a inyeccion de fault dirigida: conviene auditar la resiliencia fisica del lector y supervisar reinicios anomalos.
- Este tipo de pruebas degrada/destruye hardware (en las pruebas reportadas se danaron varios lectores del propio investigador), por lo que solo deben realizarse sobre equipo propio.
- Mitigaciones: blindaje, deteccion de manipulacion, y logica que no confie en estado residual tras un reinicio.


> [!info] Alternativa
- Los EMP chinos baratos (AliExpress, ~$18.74) para maquinas tragamonedas SI funcionan en maquinas de puntos, maquinas feriales y lavados de autos. Pero es hardware diferente y de menor calidad.

**Crosslinks**: [[EMP]], [[Glitching]], [[LF Readers]], [[HF Readers]], [[Hardware Hacking]]

---

## 18. COGES / libmikai - Sistema Cashless Roto

> [!warning] Uso responsable
> Analisis de seguridad; solo sobre sistemas propios o con autorizacion.

**Contexto**: COGES es un sistema cashless implementado en multiples dispositivos (maquinas expendedoras, etc.).

**Analisis de la vulnerabilidad**:
- Debilidad de diseno: el saldo se almacena offline en la propia tarjeta (2 bytes, maximo ~655.35 EUR) sin un respaldo server-side robusto. Esto expone el value-store del cliente a manipulacion, una clase de fallo bien conocida en sistemas cashless de saldo local.
- El sistema ha sido analizado/comprometido publicamente practicamente desde su aparicion, lo que ilustra el riesgo de confiar la integridad del saldo a la tarjeta.
- Existen herramientas historicas (p. ej. **mykey.exe**) que ponen de manifiesto esta debilidad; firmwares mas nuevos del lector detectan inconsistencias de checksum producidas por manipulaciones mal formadas.

**libmikai** (relevancia para el analisis):
- Libreria que documenta la estructura interna del sistema COGES, util para entender y caracterizar la vulnerabilidad.
- Repo: `libmikai`

> [!info] Mitigacion
- La defensa correcta es no autorizar el saldo desde la tarjeta: validacion/contabilidad server-side y deteccion de inconsistencias. Los firmwares nuevos que verifican checksums son un ejemplo de control parcial.

**Crosslinks**: [[COGES]], [[libmikai]], [[Cashless Systems]], [[Value Blocks]], [[MIFARE Classic]]

---

## 19. Hotel Vingcard - Ultralight EV1

> [!info] Nota
- En un caso practico se reporto que un hotel de la cadena Marriott con cerraduras Vingcard usaba tarjetas MIFARE Ultralight EV1.
- Cerraduras Vingcard (Marriott) usan MIFARE Ultralight EV1.
- Relacionado con el hack Unsaflok/Saflok.

**Crosslinks**: [[Hotel Locks]], [[Vingcard]], [[Ultralight EV1]], [[Marriott]]

---

## 20. ISO 15693 SLIX - Clonacion de Stickers



**Contexto**: Maquina "X" usa stickers NFC ISO 15693 SLIX (13.56 MHz). Cada vez que lee un sticker, lo recuerda y no lo reconoce de nuevo.

**Patrones identificados**:

| Dato | Patron |
|---|---|
| **UID** | Cambian solo los primeros 2 pares: `<UID_EJEMPLO>`, `<UID_EJEMPLO>`, `<UID_EJEMPLO>` (resto del UID constante entre tags) |
| **Memoria Addr 17** | Cambia entre tags: `<RAW_REDACTADO>` |
| **Memoria Addr 18** | Cambia entre tags: `<RAW_REDACTADO>` |
| **Resto memoria** | Identico, sin cambios |
| **Post-uso** | Memoria se corrompe, NFC Tools solo lee hasta Addr 0C |

**Objetivo**: Editar UID (primeros 2 pares) + memoria Addr 17-18 para que la maquina reconozca el sticker como nuevo.

**Herramientas**: Proxmark3 + stickers blank reprogramables.

> [!warning] Dificultad
- ISO 15693 SLIX puede tener proteccion de escritura.
- Se necesita verificar si los blanks son realmente re-escribibles.
- ISO 15693 no tiene proteccion de lectura nativa, se puede leer todo.

**Crosslinks**: [[ISO 15693]], [[SLIX]], [[Proxmark3]], [[UID Cloning]]

---

## 21. E-Scooters Teverun NFC Reader

**Contexto**: Lectores NFC en scooters electricos Teverun usan "super cards" (MIFARE Classic 1K) para modo enroll/aprendizaje.

**Hallazgos clave**:

1. **Super cards = MFC 1K con UID-only auth**:
 - `hf mf autopwn` revela clave `FFFFFFFFFFFF` (default key) en todos los sectores.
 - Datos del sector completamente vacios.
 - El **UID es el factor de autenticacion**.

2. **12 super cards de 12 lectores**:
 - Todos con UIDs diferentes y sin patron.
 - Probablemente cada super card esta emparejada con su reader especifico.

3. **Primera generacion**:
 - El primer tag presentado al lector se convierte en super card.
 - Esto explica por que los lectores nuevos no vienen con super cards.

4. **Lectores nuevos**:
 - Usan MIFARE Classic con UID-only.
 - Cualquier UID ISO14443A funciona (incluyendo tarjetas de transporte publico como GoCard Brisbane).
 - **NO aceptan tarjetas emuladas** (Chameleon) -- solo fisicas.
 - Gen2 magic tag pendiente de prueba.

**Comandos PM3 usados**:
```
hf mf autopwn
hf mf view -f hf-mf-076EC611-dump.bin
```

> [!tip] Post-It notes
- A veces es necesario un stack de Post-It notes como espaciador para posicionar correctamente la tarjeta en el PM3 Easy.
- Se ha observado que colocar la tarjeta ladeada en el borde de la antena funciona de forma fiable.

**Crosslinks**: [[E-Scooters]], [[MIFARE Classic]], [[UID Authentication]], [[Super Cards]]

---

## 22. RFID Filamento 3D - Creality y DRM

**Contexto**: Rollos de filamento 3D (Creality) usan tags RFID para DRM -- forzando comprar rollos del fabricante original.

- **Zenith**: Maquina de bubble wrap que tambien usa RFID en los rollos. Tag ISO 15693 (TI Tag-it HF-I Plus).
 - Dump completo obtenido con PM3.
 - Simulacion con `hf 15 sim` no reconocida por la maquina (incluso con antena desmontada).
 - User lock flags no activados.

- **wir3tap**: Script Python + GUI para filamentos Creality.
 - Repo: https://github.com/flamebarke/creality_rfid

- Los tags analizados son son Fudan FM11RF08(S).

**Crosslinks**: [[DRM]], [[ISO 15693]], [[3D Printing]], [[Creality]]

---

## 23. Bus Pirate - Identificacion de Chips

**Contexto**: Identificacion de un chip desconocido en una PCB.

**Caso de estudio**:
- Chip con marca `A4`, `HDG`, `9WP`.
- En la comunidad se identifico como **AT25SF041B** (Renesas) -- Serial Flash 4Mbit, 2.5V-3.6V.

**Cadena de adquisicion**:
1. Atmel desarrolla Serial Flash (AT25xxx "BIOS Flash").
2. Adesto Technologies adquiere la linea de Serial Flash de Atmel (2012).
3. Dialog Semiconductor adquiere Adesto Technologies.
4. Renesas Electronics adquiere Dialog Semiconductor.

**Herramientas recomendadas**:
- **Bus Pirate 5** / **Bus Pirate 5XL** / **Bus Pirate 6**: Capacidades nuevas significativas.
- Bus Pirate 3 modelos siguen siendo utiles pero mas limitados.

> [!tip] Identificacion de chips
- Contar los pines (6 vs 8 puede indicar flash serie vs otro tipo).
- Verificar Vcc/GND con el pinout del datasheet.
- Buscar marking codes en foros de fabricantes.

**Crosslinks**: [[Bus Pirate]], [[Chip Identification]], [[Serial Flash]], [[Hardware Hacking]]

---

## 24. HID iCLASS SE Reader - Legacy Credentials y Origo

**Contexto**: HID RP40 SE reader con credenciales legacy deshabilitadas. Necesita re-habilitar MIFARE Classic CSN.

**Procedimiento completo**:

1. **Sign up for HID Mobile Access Trial** (Origo):
 - URL: https://www.hidglobal.com/documents/step-step-guide-hid-mobile-access-trial-subscription
 - Usar email corporativo (Gmail requiere aprobacion manual).
 - Cuenta activa en ~10 minutos.

2. **Apply MOB (Mobile Access Bit)** al reader via **Reader Manager (RM)**:
 - RM portal: crear organizacion, agregar tecnico, registrar dispositivo.
 - Una vez aplicado el MOB, **nadie mas puede gestionar ese lector con RM ni con config cards**.
 - RM tambien desactiva las config cards.

3. **Habilitar Legacy**:
 - En RM portal: Editar Tecnico -> Dispositivo especifico -> "Enable Legacy" (solo visible bajo Elite/MOB key).
 - Solo aparece si el dispositivo esta autorizado para ese keyset.

> [!warning] Seguridad
- Habilitar credenciales legacy es un riesgo de seguridad; la decision corresponde al propietario del lector.
- **NO publicar tu MOB#** -- es un riesgo de seguridad.
- Las config cards no se venden actualmente, asi que nadie puede cargar el MOB a un reader rogue.

**Crosslinks**: [[HID iCLASS]], [[Reader Manager]], [[Origo]], [[MOB]], [[Legacy Credentials]]

---

## 25. Samsung SHP-DS705 Door Lock



**Contexto**: Cerradura digital Samsung que acepta MIFARE Classic o PIN.

**Hallazgos**:
- No detecta implante xMagic (incluso con tank circuit stickers y contacto directo con la antena del PCB).
- SI detecta CUID cards y Flipper Zero.
- **Las cerraduras Samsung SDS rechazan credenciales emuladas** (observado en la comunidad).

**Analisis de claves**:
- **Sector 10**: Claves en el diccionario default de PM3.
- **Sector 11**: Claves estaticas NO en diccionario default.
- Se confirmo experimentalmente que las claves del Sector 11 son estaticas entre dumps.

**Test de clonacion**:
- Clonar a CUID + escribir datos NTAG encima = sigue abriendo la puerta.
- No verifica toda la tarjeta, solo sectores relevantes.

**Crosslinks**: [[Samsung SDS]], [[Door Locks]], [[MIFARE Classic]], [[Implants]]

---

## 26. MIFARE Ultralight EV1 - Tearoff Counter Reset



**Contexto**: Intento de resetear contador en MIFARE Ultralight EV1 (UL21) usando script Lua de tearoff.

**Recursos**:
- Script compartido: `hf_mfu_tearoff_ev1.txt`
- Paper de referencia sobre tearoffs: [EEPROM it will all end in tears (SSTIC 2021)](https://www.sstic.org/media/SSTIC2021/SSTIC-actes/eeprom_it_will_all_end_in_tears/SSTIC2021-Article-eeprom_it_will_all_end_in_tears-herrmann_teuwen.pdf)
- Video: [Hardwear.io NL - Tearoff talk](https://www.youtube.com/watch?v=zZp5h0Tdkhk)
- El enlace al paper fue confirmado en la comunidad como la referencia correcta del trabajo.

**Crosslinks**: [[Ultralight EV1]], [[Tearoff]], [[Counter Reset]], [[EEPROM]]

---

## 27. Chameleon Ultra - Problemas de Clonacion y Rolling Codes


**Contexto**: Clonacion de MIFARE Classic 1K de acceso a apartamento con Chameleon Ultra.

**Secuencia del problema**:
1. CU clona tarjeta -> primera apertura **OK**.
2. Segundo intento con CU -> **NO funciona**.
3. Tarjeta original -> **tambien NO funciona**.
4. Lector lee continuamente pero no abre.

**Diagnostico: Rolling Code**:

```
Antes:
 original counter => 0x10
 CU counter => 0x10
 reader counter => 0x10

Despues del primer CU (ok):
 original counter => 0x10
 CU counter => 0x10 (deceive/shadow no estaba activo)
 reader counter => 0x11

Siguientes intentos (ambas tarjetas):
 tags counter => 0x10
 reader counter => 0x11 => MISMATCH -> bloqueo
```

**Datos cambiados en CU despues del primer uso**:
```
Antes: [186,51,51,43,8,0,0,0,0,0,0,0,0,170,28,151]
Despues: [186,51,51,45,8,0,0,0,0,0,0,0,0,170,232,102]
Adicional: [255,255,255,255,255,255,255,7,128,105,255,255,255,255,255,255]
```

**Causa**: El lector escribe un rolling code/counter en la tarjeta en cada autenticacion. Si el CU esta en modo "Normal" (acepta la escritura), el counter del CU se actualiza, pero el de la original no. El lector detecta la desincronizacion y bloquea ambas.

> [!warning] Solucion
- **NUNCA** usar modo "Normal" en CU contra lectores que escriben rolling codes.
- Configurar CU en modo **"Shadow"** o **"Deceive"** para que el lector crea que la escritura tuvo exito sin realmente modificar los datos.
- Si ya se desincronizo, la recuperacion requiere re-sincronizar el counter del lector con el de la tarjeta legitima (gestion del administrador del sistema).

> [!tip] Deteccion de rolling codes
- Comparar dump antes y despues de presentar al lector.
- Si cambian datos (especialmente bytes en sectors de acceso), es probable un rolling code.

**Crosslinks**: [[Chameleon Ultra]], [[Rolling Code]], [[MIFARE Classic]], [[Anti-Clone Detection]]

---

## 28. Casino RFID Pentest - Fichas y Cartas

**Contexto**: Pentest de fichas de casino RFID con presupuesto limitado y 2 dias maximo.

**Tecnologias identificadas**:
- 125kHz LF (deprecado)
- ISO 15693
- Magellan ISO 18000 3M2
- ISO 18000 3M3

**Herramientas disponibles**: Flipper Zero, HydraBus, HydraSDR, HackRF, rooted phone.

**Observaciones de la comunidad**:
- Con solo dos dias de margen, el alcance realista se limita a ejecutar `hf search` sobre las fichas; clonarlas en ese tiempo no es factible.
- Enfoque sugerido: conseguir hardware (readers, controllers) e inspeccionarlo.

> [!info] Nota
- Las fichas de casino que tuvo no dieron resultados en PM3.
- La mayoria de fichas de casino usan RFID actualmente.
- El casino en cuestion todavia usa HID Prox.

**Crosslinks**: [[Casino]], [[ISO 15693]], [[ISO 18000]], [[Pentest]]

---

## 29. Hacking Chameleon Ultra Firmware

> [!info] Nota
- Se ha reportado en la comunidad haber hackeado el firmware del Chameleon Ultra.
- Relevante para la comunidad de applied RFID hacking como ejemplo de hacking de herramientas RFID.

**Crosslinks**: [[Chameleon Ultra]], [[Firmware Hacking]]

---

## 30. LF Keyfob Tracking con Proxmark3/BladeRF



**Contexto**: Keyfob de Honda Civic 2020 perdido en casa. Se pregunta si es posible usar RF hacking para localizarlo.

**Opciones consideradas**:
- Sub-GHz: Poco probable, especialmente si la bateria del boton esta agotada.
- Hitag: Plausible pero mecanismo incierto.

> [!info] Limitacion
- Un keyfob pasivo no responde a un ping generico.
- Se necesita conocer el protocolo especifico y la frecuencia exacta.
- Si la bateria esta muerta, no hay senal que detectar.

**Crosslinks**: [[Keyfob]], [[Hitag]], [[Sub-GHz]], [[Vehicle Hacking]]

---

## 31. Proxmark3 como Dispositivo 24/7

**Contexto**: Usar PM3 + RPi en modo lectura continua (e.g., `lf t55xx info` + auto-dump).

**Problemas identificados**:

| Problema | Detalle |
|---|---|
| **Desgaste de componentes** | `lf search` continuo desgasta los componentes. Nunca testeados para carga 24/7. |
| **EEPROM del FPGA** | `lf search` seguido de `hf search` consume la EEPROM interna del FPGA. |
| **Memory leaks** | Potenciales memory leaks en firmware -- nunca upstreamed. |
| **Hardware no disenado para esto** | HW ni FW fueron disenados para uso constante. |

**Alternativas recomendadas**:
- Para lectura continua: usar un lector dedicado simple disenado para 24/7.
- Analogia recurrente en la comunidad: una multiherramienta es util, pero para colocar 100 tornillos se usa un destornillador, no una navaja multiusos; lo mismo aplica al PM3 frente a un lector dedicado.
- Chameleon Ultra DevKit: podria funcionar para propositos de desarrollo a largo plazo.

> [!tip] Para testing
- Si se hace torture testing, podria uncover memory leaks (utiles para el proyecto).
- Compilar con **Coverity static analysis** para encontrar memory leaks (sugerencia planteada en la comunidad).
- Reducir frecuencia de polling.

**Crosslinks**: [[Proxmark3]], [[FPGA]], [[Memory Leaks]], [[24/7 Operation]]

---

## 32. MIFARE Classic 1K Vulnerability Talk (THOTCON)



**Contexto**: Primera charla publica de un investigador sobre NFC, en **THOTCON** (Chicago).

- Tema: Vulnerabilidad MIFARE Classic 1K descubierta hace anos.
- THOTCON = "THree-One-Two" (312 = codigo de area de Chicago).

> [!info] Repositorio relacionado
- Fork de MIFARE Ultralight EV1 Explorer para Android (recurso de comunidad)

**Crosslinks**: [[THOTCON]], [[MIFARE Classic]], [[Conference Talks]]

---

## 33. Toies to Life - Skylanders y Tonies

**Contexto**: Escaneo de figuras NFC (Skylanders)

- En un caso practico se reporto el desmontaje de un portal Skylanders BLE, montado en una tapa de vaso de Starbucks, con una app iOS propia para escanear figuras en una tienda Toys'R'Us.
- Repo de Tonies para Flipper Zero: https://github.com/nortakales/flipper-zero-tonies

**Crosslinks**: [[Toys to Life]], [[Skylanders]], [[Tonies]], [[BLE]]

---

## 34. Betech LF Locks (India)

**Contexto**: Caso documentado de un supuesto "brute force" de un lock Betech (LF t55xx), originalmente difundido en redes sociales.

**Datos tecnicos**:
```
Config block: 001480E0
Block 1: 52588B45
Block 2: 01000000
Blocks 3-7: 00000000
```

**Observaciones:**:
- Config block `001480E0` no coincide con Sequence Terminator mostrado en imagen.
- Auto-detect reporta ST=true, pero seteo manual reporta ST=false. Posible bug en `lf t55xx info`.
- Una hipotesis tecnica planteada es que podria tratarse de un artefacto de modulacion con bitrate 128.

**Observaciones de la comunidad**:
- El config no tiene bit PWD seteado, asi que no habia necesidad de "bruteforcear".
- Simplemente `lf t55xx detect` + `lf t55xx dump` + escribir a otra tag.
- Identificado como sistema Betech, posiblemente en India.

```
lf t55xx info
lf t55xx detect
lf t55xx dump
```

> [!tip] Identificacion automatica
- Se agrego soporte para identificar Betech en `lf t55xx info` (pull latest firmware).

**Crosslinks**: [[Betech]], [[T55xx]], [[LF Locks]], [[India]]

---

## 35. ISO 14443 Relay Attack con ESP32

**Contexto**: Construccion de dos dispositivos para relay attack en ISO 14443-3/4 usando dos ESP32 con modulos reader.

**Problema**: Modulos PN5XX tienen el primer byte del UID fijado por el fabricante, problematico para simulacion.


**Crosslinks**: [[ISO 14443]], [[Relay Attack]], [[ESP32]], [[PN532]]

---

## 36. Bluetooth BLE Access Control (Kindoo)


**Contexto**: Sistema de control de acceso Kindoo que usa BLE para conectar a un door strike.

**Recurso**: [SmartLockPicking - BLE HackMe](https://smartlockpicking.com/ble_hackme/)

- 95% de probabilidad de que sea BLE (no Bluetooth Classic).
- Cross-breed interesante entre BLE y conceptos de RFID.

> [!info] Nota
- Fuera del alcance de la comunidad si es puramente Bluetooth.
- Relevant si los lectores smart card tambien hacen contactless.

**Crosslinks**: [[BLE]], [[Kindoo]], [[Smart Locks]], [[Bluetooth]]

---

## 37. MIFARE Classic Value Block Manipulation

> [!warning] Uso responsable
> Analisis de seguridad; solo sobre sistemas propios o con autorizacion.

**Contexto**: Tarjeta que solo decrementa (access bytes `73c4b800`).

**Vulnerabilidad conocida (value blocks client-side)**: Los value blocks de MIFARE Classic, junto con su esquema de ACLs basado en claves estaticas, no ofrecen integridad real frente a un atacante que controla la tarjeta. Es una clase de fallo bien documentada: cuando el saldo/valor se confia al lado cliente, los controles de acceso del propio chip pueden eludirse.

- **Magic tags** (Gen1/Gen4) y **emuladores** (Chameleon, PM3) ignoran las ACLs porque permiten reescribir bloques arbitrariamente — ilustran por que las ACLs del chip no son una frontera de confianza.
- La comunidad ha documentado tecnicas de manipulacion de value blocks (p. ej. restore/transfer entre sectores) que evidencian la ausencia de integridad server-side. Se mencionan como caracterizacion de la debilidad, no como guia operativa.
- **Mitigacion**: no almacenar valor de forma autoritativa en la tarjeta; contabilidad y validacion server-side.

**RFTech WorldKey Lite (vending)**:
- Unknown KDF crypto-based para derivar key 0b.
- Otras claves calculadas via XOR table desde key 0b.
- Al menos una clave no derivada de KDF (MAD key o `FFFFFFFFFFFF`).
- Auths sucesivos son nested, asi que mfkey32 no funciona contra el lector.
- Tags recientes son **Fudan 0390** (no vulnerables a nested/hardnested).
- Datos encriptados + value blocks decrement-only en el proceso de encriptacion.
- Alguien reverso el KDF y vende generacion de claves como servicio.

> [!warning] Software maldito
- Se ha reportado que el software de configuracion del lector tiene un diseno extremadamente deficiente.
- Las traducciones de la UI se manejan cargando un archivo XLSX en runtime y obteniendo strings de la celda correcta (fila = indice, columna = idioma).

**Crosslinks**: [[MIFARE Classic]], [[Value Blocks]], [[KDF]], [[Fudan 0390]], [[mfkey32]]

---

## 38. Aptos Coreanos - MIFARE Classic con Rolling Code



**Contexto**: Cerraduras digitales coreanas (edificios de apartamentos) que usan MIFARE Classic.

**Hallazgos**:
- Tags mayormente MIFARE Classic, muy faciles de clonar.
- Apartamentos coreanos antiguos no usan autenticacion real.
- La cerradura emite un chillido penetrante al desbloquear.
- Sector 10 Key A obtenible con diccionario de Flipper Zero Unleashed.
- **Sector 10 Key B** no encontrada con diccionario.
- Se confirmo en la comunidad que las claves del Sector 11 son estaticas (mismo patron que Samsung SDS).

> [!info] Samsung SDS Pattern
- Se ha observado que los locks coreanos comparten el patron de claves estaticas Sector 10/11 con los Samsung SDS.

**Crosslinks**: [[Korean Apartments]], [[MIFARE Classic]], [[Samsung SDS]], [[Rolling Code]]

---

## 39. Recopilacion de Charlas y Recursos

**awesome-rfid-talks** (dandri):
- Repo: https://github.com/doegox/awesome-rfid-talks/
- Coleccion de charlas sobre RFID.

**Papers y talks mencionados**:
- [EEPROM Tearoff Paper (SSTIC 2021)](https://www.sstic.org/media/SSTIC2021/SSTIC-actes/eeprom_it_will_all_end_in_tears/SSTIC2021-Article-eeprom_it_will_all_end_in_tears-herrmann_teuwen.pdf)
- [Hardwear.io NL Tearoff Video](https://www.youtube.com/watch?v=zZp5h0Tdkhk)
- NFC Relay Tesla Paper (NFC-relay-TESlA) — adjunto privado de comunidad — sustituir por la version publica del paper.
- [Turnstiles from a Hacker's Perspective (PrideSec)](https://blog.pridesec.com.br/en/turnstiles-from-a-hacker-perspective-part-2/)
- ForeFree 2.0 Teeing Up New Exploits (recurso de comunidad)
- [RTSP Exploit en Smart Card Readers](https://zwclose.github.io/2024/10/14/rtsper1.html)
- MIFARE Ultralight EV1 Explorer (Android) (recurso de comunidad)
- [Creality RFID Parser](https://github.com/flamebarke/creality_rfid)
- [Flipper Zero Tonies](https://github.com/nortakales/flipper-zero-tonies)

**Crosslinks**: [[Conference Talks]], [[Papers]], [[Resources]]

---

## Troubleshooting

| #   | Problema                                                               | Solucion                                                                                                    |
| --- | ---------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| 1   | Chameleon Ultra no lee tag LF                                          | CU solo lee ASK EM410x en LF. Verificar tipo de modulacion. Usar PM3 para LF.                               |
| 2   | ESP RFID Tool no captura Wiegand                                       | Flashear firmware reciente. Reset con J3. No tocar settings WiFi.                                           |
| 3   | `hf mf restore` falla en bloque 0 (Gen1a)                              | `restore` usa escritura estandar. Para Gen1a usar `cload` o `csetblk`/`csetuid` para bloque 0 primero.      |
| 4   | CU clonada funciona una vez, despues nada (y tarjeta original tampoco) | Rolling code del lector desincronizo counters. Configurar CU en modo Shadow o Deceive.                      |
| 5   | PM3 Easy no lee tarjeta posicionada normalmente                        | Usar Post-It notes como espaciador, o colocar tarjeta ladeada en el borde de la antena.                     |
| 6   | Samsung SHP-DS705 no detecta implant xMagic                            | Samsung SDS locks no detectan credenciales emuladas/implants. Usar CUID card fisica.                        |
| 7   | Teverun e-scooter reader no acepta tarjeta emulada (Chameleon)         | Reader detecta emulacion. Probar con Gen2 magic tag fisica.                                                 |
| 8   | `hf 15 sim` (ISO 15693) no reconocido por maquina                      | Simulacion ISO 15693 del PM3 puede no ser compatible con todos los lectores. Probar escritura a tag fisico. |
| 9   | Lectores RFTech WorldKey Lite detectan magic tags                      | FW actualizado verifica Gen2 via `block0 write`. FUID mas seguro.                                           |
| 10  | `lf t55xx info` reporta Sequence Terminator incorrecto                 | Bug en auto-detect con bitrate 128. Seteo manual muestra valor correcto. Pendiente fix.                     |
| 11  | HID RP40 SE no lee MIFARE Classic CSN                                  | Legacy credentials deshabilitadas. Aplicar MOB via Origo + RM portal para habilitar.                        |
| 12  | Origo trial signup con Gmail requiere aprobacion manual                | Usar email corporativo para aprobacion instantanea.                                                         |
| 13  | `mykey.exe` (COGES) brickea tags en lectores nuevos                    | mykey corrompe checksum. Usar libmikai en su lugar.                                                         |
| 14  | Autopwn reporta "blank keys" en MFC                                    | `FFFFFFFFFFFF` es la default key, no blank. Es valida. Si sectores estan vacios, auth es UID-only.          |
| 15  | Betech lock "brute force" innecesario                                  | Si config block no tiene bit PWD, solo se necesita detect + dump + write.                                   |

---

## Tabla de Comandos Proxmark3

| Comando | Parametro | Descripcion |
|---|---|---|
| `hf mf autopwn` | - | Ataque automatico completo contra MIFARE Classic (descubre claves, dumpea) |
| `hf mf cload` | `-f <dump_file>` | Carga dump completo a tarjeta magic Gen1a (incluye bloque 0/UID) |
| `hf mf restore` | `-f <dump_file>` | Restaura dump a tarjeta NO magic (NO cambia bloque 0) |
| `hf mf csetblk` | `-b 0 -d <hex_data>` | Escribe bloque 0 directamente en tarjeta magic Gen1a |
| `hf mf csetuid` | `-u <UID_hex>` | Cambia UID de tarjeta magic Gen1a |
| `hf mf view` | `-f <dump.bin>` | Visualiza contenido de dump binario |
| `hf mf write` | bloque especifico | Escritura estandar de bloque (NO funciona en bloque 0 de Gen1a) |
| `hf search` | - | Busca automaticamente tags HF en el campo |
| `lf search` | - | Busca automaticamente tags LF en el campo |
| `lf t55xx info` | - | Muestra informacion de tag T55xx detectado |
| `lf t55xx detect` | - | Detecta configuracion de modulacion del T55xx |
| `lf t55xx dump` | - | Dumpea toda la memoria del T55xx |
| `lf simfsk` | parametros FSK | Simula tag LF con modulacion FSK |
| `hf 15 sim` | parametros ISO 15693 | Simula tag ISO 15693 |
| `hf 15 dump` | - | Dumpea tag ISO 15693 |
| `hf 15 read` | direccion de bloque | Lee bloque especifico de tag ISO 15693 |
| `hf 15 write` | direccion + datos | Escribe bloque en tag ISO 15693 |

---

## Tabla de Herramientas y Hardware

| Herramienta | Frecuencias | Capacidades | Limitaciones |
|---|---|---|---|
| **Proxmark3 RDV4** | LF 125kHz + HF 13.56MHz | Sniff, clone, brute force, simulate, dump | No disenado para 24/7 |
| **Proxmark3 Easy** | LF 125kHz + HF 13.56MHz | Lectura/escritura MFC, LF | Antena HF de menor ganancia |
| **Proxmark3 RDV4 + Blueshark** | LF + HF | Relay attacks de largo alcance | Costoso |
| **Chameleon Ultra** | LF 125kHz + HF 13.56MHz | Emulacion LF+HF, clonacion | LF solo ASK EM410x; detectado por algunos readers |
| **Chameleon Mini** | HF 13.56MHz | Emulacion HF | Sin LF |
| **Flipper Zero** | LF, HF, Sub-GHz | Lectura/escritura, UX amigable | FW stock limitado; SDS locks rechazan emulacion |
| **ESPKey** | N/A (Wiegand intercept) | Harvest credentials, replay Wiegand | Solo Wiegand (no OSDP) |
| **ESP RFID Tool** | N/A (Wiegand capture) | Captura OTA Wiegand | WiFi inestable, firmware sketchy |
| **Bus Pirate 5/6** | Multiples protocolos serie | Identificacion de chips, SPI, I2C, UART | No es lector RFID per se |
| **Magspoof** | Campo magnetico | Emulacion tarjetas magneticas | Solo magstripe, no RFID |
| **HackRF** | 1MHz-6GHz | SDR banda ancha, analisis espectral | No lee/escribe RFID directamente |
| **HydraBus** | Multiples buses | Bus hacking, raw protocolos | Requiere conocimiento bajo nivel |

---

## Referencias y Links Externos

- [TechCrunch - Aiphone NFC Bug](https://techcrunch.com/2022/11/10/aiphone-door-entry-nfc-bug/)
- [Wired - Saflok Unsaflok](https://www.wired.com/story/saflok-hotel-lock-unsaflok-hack-technique/)
- [Turnstiles Hacker Perspective (PrideSec)](https://blog.pridesec.com.br/en/turnstiles-from-a-hacker-perspective-part-2/)
- [Samy Kamkar Magspoof](https://github.com/samyk/magspoof)
- [RedSpoof](https://github.com/devBioS/RedSpoof)
- [Awesome RFID Talks](https://github.com/doegox/awesome-rfid-talks/)
- [EEPROM Tearoff Paper (SSTIC 2021)](https://www.sstic.org/media/SSTIC2021/SSTIC-actes/eeprom_it_will_all_end_in_tears/SSTIC2021-Article-eeprom_it_will_all_end_in_tears-herrmann_teuwen.pdf)
- [Hardwear.io Tearoff Video](https://www.youtube.com/watch?v=zZp5h0Tdkhk)
- NFC Relay Tesla Paper (NFC-relay-TESlA) — adjunto privado de comunidad — sustituir por la version publica del paper.
- MIFARE UL EV1 Explorer (Android) (recurso de comunidad)
- [Creality RFID Parser](https://github.com/flamebarke/creality_rfid)
- [Flipper Zero Tonies](https://github.com/nortakales/flipper-zero-tonies)
- [Farpointe Keypad Mode Reference](https://www.farpointedata.com/downloads/qsg_and_ref/KeypadMode_REF.pdf)
- [HID Mobile Access Trial Guide](https://www.hidglobal.com/documents/step-step-guide-hid-mobile-access-trial-subscription)
- [SmartLockPicking BLE HackMe](https://smartlockpicking.com/ble_hackme/)
- ForeFree 2.0 Exploits (recurso de comunidad)
- [RTSP Smart Card Reader Exploit](https://zwclose.github.io/2024/10/14/rtsper1.html)
- [TI Tag-it HF-I Plus Datasheet](https://www.ti.com/lit/ug/scbu004b/scbu004b.pdf)
- [Renesas AT25SF041B Info](https://community.renesas.com/memory/f/memory-products/32060/at25sf041b---confirm-on-chip-marking)
- [Magspoof Github](https://github.com/samyk/magspoof)
- [Adesto Technologies Acquisition (BusinessWire)](https://www.businesswire.com/news/home/20121001005462/en/Adesto-Technologies-Acquires-Atmel%E2%80%99s-Serial-Flash-Product-Families)