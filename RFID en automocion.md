---
title: "RFID en automocion"
aliases:
 - car-related
 - automotive RFID
 - car hacking RFID
 - immobilizer RFID
 - car key cloning
tags:
 - car
 - automotive
 - RFID
 - immobilizer
 - NFC
 - proxmark3
 - hitag
 - desfire
 - LF
 - HF
date: 2026-06-08
---

# RFID en automocion

> [!warning] Uso responsable
> Esta nota documenta investigación de seguridad, análisis técnico y modelos de amenaza sobre sistemas RFID/NFC/PACS. Úsala solo en laboratorio, hardware propio o entornos con autorización explícita. No debe aplicarse sobre sistemas ajenos, activos o en producción.

---

## Tabla de Contenidos

- [[#1. Transponders de Inmovilizador por Marca y Protocolo]]
- [[#2. Hitag2 - Captura y Clonado]]
- [[#3. ID48 (Megamos) y ID46]]
- [[#4. ID48 96-bit y XHorse Keytool Lite]]
- [[#5. ID49 / PCF7953 / Hitag Pro]]
- [[#6. PKE - Passive Keyless Entry]]
- [[#7. HackRF y Captura 125 kHz en Vehiculos]]
- [[#8. BMW Service Card / Digital Key (DESFire EV2)]]
- [[#9. Lucid Motors Valet Key (DESFire)]]
- [[#10. Tarjetas de Carga EV (Electric Vehicle Charging)]]
- [[#11. Tarjetas de Carsharing y Alquiler]]
- [[#12. JLR (Jaguar Land Rover) - PCF7953 Hitag Pro]]
- [[#13. Nissan - Transponder 125 kHz]]
- [[#14. Volvo - EM4x70 / ID48]]
- [[#15. Vehiculos Electricos - AusPost, BYD, Mercedes, Tesla]]
- [[#16. Antenas y Hardware Especializado]]
- [[#17. Reproposito de Componentes Automotrices]]
- [[#18. Car2Go y Free2move]]
- [[#19. Connected Car Consortium NFC Digital Keys]]
- [[#20. Recursos, Papers y Herramientas Externas]]
- [[#21. Troubleshooting]]
- [[#22. Comandos Proxmark3 Relevantes]]

---

## 1. Transponders de Inmovilizador por Marca y Protocolo

Los transponders de inmovilizador automotriz operan predominantemente en **125 kHz (LF)**. La tecnologia varia significativamente por fabricante y ano.

| Fabricante | Chip / Protocolo | Frecuencia | Tipo | Dificultad de Clonado |
|---|---|---|---|---|
| Volvo (antiguos, ~2004-2008) | EM4x70 (ID48 / Megamos) | 125 kHz LF | Pasivo | Medio - tiene cifrado |
| VW / Audi / Skoda / Seat | ID48 (Megamos) | 125 kHz LF | Pasivo | Medio-Alto (96-bit requiere calculo online) |
| VW (MQB, 4A) | XT27B / AT100 | 125 kHz LF | Pasivo | Alto |
| JLR (Range Rover Evoque 2016) | PCF7953 (NXP) / Hitag Pro / ID49 | 125 kHz LF + UHF | Activo (LF pasivo + UHF) | Muy Alto - soporte limitado en PM3 |
| Ford Transit 2023 (Turquia) | HU101 (mecanico) + transponder | 125 kHz LF | Pasivo | Medio |
| Nissan Rogue 2014 | Transponder 125 kHz (top remote) | 125 kHz LF | Pasivo | Medio |
| Old Volvos | ID48 en modo `lf em 4x70` | 125 kHz LF | Pasivo | Medio |
| Fobik ( Chrysler / Dodge ) | Hitag2 (crypto mode) + ID46 | 125 kHz LF | Pasivo | Alto |
| BMW (2026) | DESFire EV2 (service card) | 13.56 MHz HF | Pasivo NFC | Muy Alto |
| Lucid Motors | DESFire (AES mutual auth) | 13.56 MHz HF | Pasivo NFC | Muy Alto |
| BYD | HF RFID (proprietario) | 13.56 MHz HF | Pasivo NFC | Desconocido |

> [!info] Identificacion del transponder
> Los transponders de inmovilizador suelen ser capsulas de vidrio (tamano de un grano de arroz grande) o formas plasticas integradas en el key fob. Para identificar la tecnologia exacta, es necesario conocer marca, modelo, ano y pais del vehiculo.

> [!warning] Codigo PIN de 4 digitos
> Un sticker con codigo de 4 digitos encontrado en la documentacion del vehiculo NO suele ser suficiente para clonar el transponder. Se necesita sniffar el trafico entre llave e inmovilizador.

---

## 2. Hitag2 - Captura y Clonado

### 2.1 Comandos Relevantes

| Comando | Parametro | Descripcion |
|---|---|---|
| `lf hitag read` | - | Lectura basica de tag Hitag |
| `lf hitag sniff` | - | Captura pasiva de trafico Hitag2 |
| `lf hitag write` | - | Escritura en tag Hitag |
| `lf hitag info` | - | Informacion del tag Hitag detectado |

### 2.2 Datos Requeridos para Hitag2 en Crypto Mode

Para Hitag2 en modo crypto, se solicita coleccionar:
- **UID** del tag
- **Nr** (nonce del reader)
- **Ar** (answer/response del tag)

> [!warning] Uso responsable
> Solo sobre vehiculos/credenciales propios o con autorizacion; aplicarlo sobre vehiculos ajenos es delito.

> [!tip] Coleccion de datos Hitag2 (contexto de investigacion)
> Las tuplas UID/Nr/Ar son los datos de entrada del criptoanalisis publicado de Hitag2 (Garcia, Verdult et al., "Gone in 360 Seconds"; herramientas ht2crack de la familia rtfcode/Kev Sheldrake). En investigacion academica y de seguridad, recopilar estas tuplas de capturas propias permite reproducir la recuperacion de clave descrita en esos papers y evaluar la debilidad del cifrado LFSR de 48 bits.
> **Estado:** marco de investigacion publicado; ver [[Hitag family]] §5.

### 2.3 Consideraciones por Vehiculo

- **Fobik (Chrysler/Dodge):** Usa Hitag2 en crypto mode, adicionalmente tiene ID46
- **Volvos antiguos (2008-2009):** Hitag2 es comun, pero se necesita sniffar trafico. Guardar la llave original es imprescindible.

---

## 3. ID48 (Megamos) y ID46

### 3.1 ID48 - Comandos y Acercamiento

| Comando | Parametro | Descripcion |
|---|---|---|
| `lf em 4x70` | - | Comandos para EM4x70 (sinonimo de ID48/Megamos en Volvos antiguos) |
| `lf em 4x70 info` | - | Informacion del tag EM4x70 |
| `lf em 4x70 read` | - | Lectura del tag EM4x70 |
| `lf em 4x70 write` | - | Escritura en tag EM4x70 |

### 3.2 ID48 - Clonado y Limitaciones

- Megamos ID13 es un chip extremadamente antiguo 
- ID48 en Volvos antiguos se maneja con los comandos `lf em 4x70`
- Para JLR: Ver [[#12. JLR (Jaguar Land Rover) - PCF7953 Hitag Pro]]

### 3.3 ID46

- Usado en conjunto con Hitag2 en llaves tipo Fobik (Chrysler/Dodge)
- Protocolo distinto a ID48; requiere herramientas especializadas (XHorse, etc.)

---

## 4. ID48 96-bit y XHorse Keytool Lite

### 4.1 Estado del Soporte

| Herramienta | ID48 Basico | ID48 96-bit Online | Notas |
|---|---|---|---|
| XHorse Keytool Lite | Soportado | Confuso - pantalla dice si, info dice no | Incluye 300 puntos (6 wire remotes) |
| XHorse Keytool Mini | Soportado | Soportado | Mas capacidad |
| Autel KM100 | Solo simulacion con 96-bit key conocido | No - sin calculo online | Puede generar blanks y simular |
| XHorse VVDI Bee | Soportado | Reportado como soportado | Necesita confirmacion |

> [!warning] Sistema de creditos XHorse
> El calculo ID48 96-bit en Keytool Lite cuesta **100 puntos**. El clonado basico de ID48 (sin 96-bit) no requiere puntos. El dispositivo informa informacion contradictoria entre la pantalla de clonado y la pantalla de info de licencia.

### 4.2 Chips Compatibles para Clonado Avanzado

- **XT27B**: Necesario para MQB y 4A. Se encuentran dentro de los remotos "feos" de Volkswagen B5 (~$8 USD)
- **AT100**: Super chips de Autel, compatibles con MQB y 4A. Usados con Autel KM100
- **XT27A**: Modelo anterior, menos capaz que XT27B

### 4.3 Tabla de Referencia Inversa

> [!tip] Tabla de lookup inversa ID48 96-bit
> En discusiones de comunidad se ha planteado la posibilidad de generar y publicar una tabla de lookup inversa de gran tamano (del orden de 12 TB) que permitiria derivar claves ID48 96-bit sin recurrir al calculo online. Es una tabla rainbow para este proposito.
> **Estado:** hipotesis / propuesta no materializada.

---

## 5. ID49 / PCF7953 / Hitag Pro

### 5.1 Identificacion

- **PCF7953** = NXP ACTIC-Pro
- Protocolo: **Hitag Pro** a 125 kHz para la parte pasiva del inmovilizador
- Tambien tiene comunicacion **UHF** (para la parte activa del key fob)
- Usado en **JLR (Jaguar Land Rover)**, por ejemplo Range Rover Evoque 2016
- Tambien referido como **ID49** o posiblemente **HiTag3**

### 5.2 Soporte en Proxmark3

> [!warning] Sin soporte directo en PM3
> El Proxmark3 soporta Hitag S, Hitag mu y Hitag 2. **Hitag Pro NO esta soportado** actualmente en PM3. No hay soluciones conocidas para este tipo de tag mas alla de reprogramar el ECU del vehiculo.

### 5.3 Datasheet y Referencia

- Datasheet disponible en DigiKey: `https://www.digikey.com/en/products/detail/nxp-usa-inc/PCF7953MTTC1AC2200/4020490`
- Caracteristica clave: "The combination of LF challenge and UHF response delivers low power consumption and long battery life."
- Tiene un lado LF completamente pasivo para cuando la bateria del tag esta muerta
- ROM custom para codigo de cliente -- no existe solucion universal para LF+UHF

---

## 6. PKE - Passive Keyless Entry

### 6.1 Descripcion del Sistema

PKE (Passive Keyless Entry) en vehiculos usa **multi-banda**:
- **125 kHz**: Senal LF que "despierta" el keyfob (hace que chirpie)
- **314/443 MHz**: Respuesta UHF del keyfob

### 6.2 Modelo de Amenaza: Relay Attack PKE

> [!warning] Uso responsable
> Solo sobre vehiculos/credenciales propios o con autorizacion; aplicarlo sobre vehiculos ajenos es delito.

El modelo de amenaza del relay PKE explota que el vehiculo despierta el keyfob con LF (125 kHz) y el keyfob responde por UHF (314/443 MHz) sin verificar la distancia fisica. En un relay, dos dispositivos puenteados extienden ese enlace LF/UHF entre el coche y la llave (aunque esten lejos), de modo que el vehiculo cree que la llave esta cerca. Es un ataque conceptual de retransmision documentado academicamente, no una receta operativa.

> [!info] Mitigacion defensiva
> Este es precisamente el ataque que mitigan los esquemas de **UWB / time-of-flight** (medicion de distancia real con banda ultra ancha) presentes en la especificacion CCC Digital Key 3.0 y en PKE modernos. Defensas adicionales: fundas/bolsas Faraday para la llave, deshabilitar el PKE pasivo cuando el fabricante lo permite, y deteccion de movimiento en el keyfob.

> [!tip] Referencia recomendada
> Desde RF Village se produjeron videos sobre el modelo de amenaza de relay attacks PKE. Tambien se puede consultar RF Hackers Sanctuary.

### 6.3 Raptor Capture / GNU Radio

| Recurso | URL | Notas |
|---|---|---|
| Raptor Capture | `https://github.com/tb69rr/Raptor_Capture` | Scripts GNU Radio Companion |
| gr-reveng | Modulo requerido | Problemas de compilacion: escrito en Python2, nunca actualizado. Recomendacion observada en comunidad: compilar dentro de un contenedor Docker |
| RF Hackers Sanctuary | Comunidad | Mejor lugar para preguntas sobre RF avanzado |

---

## 7. HackRF y Captura 125 kHz en Vehiculos

### 7.1 Capacidad del HackRF a 125 kHz

> [!info] HackRF si puede transmitir/recibir a 125 kHz
> Se ha documentado experimentalmente que un HackRF con la antena adecuada no tiene problema para recibir y transmitir a 125 kHz. Con clones chinos del HackRF pueden aparecer dificultades.
> **Estado:** confirmado experimentalmente en comunidad.

### 7.2 Requisitos para 125 kHz con HackRF

- **Antena bien afinada** es critica
- HackRF original funciona muy bien; clones chinos pueden tener problemas
- La frecuencia minima oficial es 1 MHz pero puede operar a 125 kHz con rendimiento reducido

### 7.3 Proxmark3 como Alternativa

> [!warning] PM3 no es transceptor de radio
> En discusiones de comunidad se ha senalado que el Proxmark3 no es capaz de hacer relay y, de hecho, no es un transceptor de radio. El PM3 puede funcionar como transmisor de radio de manera muy basica, pero es mucho menos capaz que un HackRF para aplicaciones de relay.

---

## 8. BMW Service Card / Digital Key (DESFire EV2)

### 8.1 Identificacion del Tag

| Propiedad | Valor |
|---|---|
| UID | `0x049090AAXXXXXX` |
| Familia | MIFARE |
| Fabricante | NXP Semiconductors |
| Tipo IC | DESFire |
| Nombre IC | EV2 |
| Memoria | 16384 Bytes |
| Tecnologia | ISO/IEC 14443-4 |
| Version Major | `0x42` |
| Version Minor | `0x00` |
| Fecha Produccion | Semana 08, 2024 |
| Lectura NFC TagInfo (iOS) | "Tag type: ISO 14443-4 Mifare DESFire, Technologies: Type A, ISoDep" |

### 8.2 Los 3 Elementos de Llave BMW

1. **Key Fob**: Llave fisica tradicional con botones
2. **Digital Key / Service Card**: Tarjeta NFC DESFire EV2 (la que se intenta clonar)
3. **Setup Key**: Tarjeta NFC simple que contiene una URL con una secret key

> [!warning] Limitacion de BMW
> El vehiculo solo soporta **1 tarjeta activa a la vez**. No se pueden tener 2 service cards activas simultaneamente. La tarjeta se vende por ~$20 USD (o A$41.90 con envio), pero NO es un clon -- es una llave nueva que reemplaza la anterior.

### 8.3 Estado de Clonado

> [!danger] No factible actualmente
> - No existen **magic tags DESFire** en el mercado
> - La tarjeta usa cifrado DESFire EV2
> - Es posible que BMW no implemente el cifrado correctamente (la documentacion sugiere no usar la tarjeta para uso diario), pero esto no esta confirmado
> - Sniffar el trafico entre tarjeta y reader del vehiculo seria el primer paso de investigacion

### 8.4 Referencia BMW Digital Key

- Documento oficial: `https://www.bmwusa.com/content/dam/bmw/common/connected-drive/pdf/2025/GSG_BMWDigitalKey.pdf`
- Compatibilidad Samsung Wallet: `https://www.samsung.com/ca/support/apps-services/what-is-digital-key/`
- Se puede compartir la llave digital con hasta 5-18 personas via smartphone
- La llave de smartphone es **dinamica** y diferente de la service card fisica

---

## 9. Lucid Motors Valet Key (DESFire)

### 9.1 Analisis del Tag

| Propiedad | Valor |
|---|---|
| Tipo | DESFire (AES mutual auth) |
| App 1 | Access control & security #0 - AID `0xF52100` |
| App 2 | Unknown application - AID `0x4B4550` ("KEP") |
| App 1 Caracteristicas | Key ID string, todo free access |
| App 2 Caracteristicas | Sin archivos, pero capaz de AES mutual auth con 3 claves diferentes |

### 9.2 Observaciones de Seguridad

> [!info] Diseno peculiar de la tarjeta
> En analisis de comunidad se ha descrito el diseno de la tarjeta como una serie de elecciones poco habituales:
> - Una app con key ID accesible libremente
> - Otra app sin archivos pero con AES mutual auth (3 claves)
> - El LED de la tarjeta viene desde **dentro del cuerpo** de la tarjeta

### 9.3 Rutas Potenciales para Explotacion/Analisis

1. Obtener la clave DESFire (seria notable si todas usan la misma clave, o si el KDF esta en el firmware)
2. Escribir un applet compliant con Connected Car Consortium para cargar en un implant/tag y activar el proceso de pairing

---

## 10. Tarjetas de Carga EV (Electric Vehicle Charging)

### 10.1 Resumen de Tarjetas Identificadas

| Servicio | Tipo | Tecnologia | Seguridad | Pais |
|---|---|---|---|---|
| Z Energy EV Charge Tag | Tag gratuito en estaciones Z | MFC 1K 4b nUID (sospechado) | Probablemente UID-only | Nueva Zelanda |
| BP Charge NZ | Tarjeta de carga | MFU C | Password: `BREAKMEIFYOUCAN!` (transport key NXP) | Nueva Zelanda |
| Mercedes-Benz Wallbox | RFID card para wallbox | DESFire (probable) | Desconocido | Global |
| Tesla | Tarjeta de acceso vehiculo | Proprietario | Proprietario | Global |
| BYD | Tarjeta de acceso vehiculo | HF RFID | Desconocido | China/Global |
| Parking (decommissioned) | Tarjeta de parking | MFC 1K | UID-only + magstripe | Australia |

### 10.2 BP Charge NZ - Detalle Tecnico

> [!tip] Password confirmada con PM3
> Se ha confirmado experimentalmente con Proxmark3 que la password del tag BP Charge NZ es **`BREAKMEIFYOUCAN!`** -- la NXP in-memory transport key por defecto.
> - Flipper Zero lee 44/48 paginas
> - NFC TagInfo by NXP reporta: "Authentication information - Default sample key"
> - Resultado: todo excepto las primeras 3 paginas esta vacio, las ultimas 4 paginas son donde esta la key
> - **Solo usa UID** para autenticacion

### 10.3 Z Energy EV Charge Tag

- Gratuito en cualquier estacion Z con carga EV onsite
- Requiere numero de telefono neozelandes para obtener informacion
- Ubicaciones: `https://www.z.co.nz/find-a-station?s=evchargingfastorultrafast`

### 10.4 Mercedes-Benz Wallbox RFID Card

- Referencia: `https://www.mercedes-benz.com.au/en/buy/product/A0009056519/RFID_card_for_Mercedes-Benz_Wallbox`
- Precio: ~A$41.90 con envio (AUD$42 delivered)
- Es para el wallbox de carga, no para el vehiculo

---

## 11. Tarjetas de Carsharing y Alquiler

### 11.1 Zipcar / GoGet

| Servicio | Tipo | Tecnologia | Notas |
|---|---|---|---|
| Zipcar | LF Card | AWID len:40, Wiegand: `<ofuscado>` | Raw: `<ofuscado>` |
| GoGet | LF Card | AWID (similar a Zipcar) | Mismo formato que Zipcar |
| Modo | LF Card | LF | Canada |

> [!example] Lectura de Zipcard con PM3
> ```
> [=] Note: False Positives ARE possible
> [=]
> [=] Checking for known tags...
> [=]
> [+] AWID - len: 40 -unknown- (XXXXX) - Wiegand: <ofuscado>, Raw: <ofuscado>
> [+] Valid AWID ID found!
> [=] Couldn't identify a chipset
> ```

### 11.2 AusPost (Australia Post) eDV

Vehiculos electricos de entrega de Australia Post usan un sistema de fob con 3 opciones:
1. **Manual**: Llave regular
2. **RFID**: Tag debe estar sobre el reader
3. **Keyless Go**: Proximidad de 2 metros

Documentacion:
- `https://kyburz-switzerland.ch/library/2020_Broschuere_Kyburz_DXP_DXC_JAG_53a6.pdf`
- `https://kyburz-switzerland.ch/library/DXP_Aus_EN_20180214_mail_26cb.pdf`
- `https://kyburz-switzerland.ch/library/General_Operating-Instructions-DXC_V1.3_210409_EN_a5ca.pdf`

### 11.3 Etiquetas de Korea del Sur (Rental Cars)

- Tags LF EM-Micro encontrados en coches de alquiler en Korea del Sur
- Posiblemente para check-in en sistema de gestion de llaves o identificacion de vehiculo
- No se encontro reader visible en el vehiculo

---

## 12. JLR (Jaguar Land Rover) - PCF7953 Hitag Pro

### 12.1 Identificacion del Hardware

| Propiedad | Valor |
|---|---|
| Vehiculo | Range Rover Evoque 2016 |
| Chip | PCF7953 ACTIC-Pro (NXP) |
| Protocolo | Hitag Pro a 125 kHz |
| Transponder | Bajo la bobina con logo Premo (Espana) |
| Hardware PM3 | Proxmark3-dev RDV4 |

### 12.2 Estado del Intento de Lectura

> [!warning] Sin exito hasta ahora
> En un caso practico reportado en comunidad:
> - Se intento leer con PM3 RDV4 sin exito
> - Se instalo antena de ferrita --> **aun sin exito**
> - El chip PCF7953 es un tag activo (LF pasivo + UHF activo) no soportado por PM3
> **Estado:** observado en comunidad; pendiente de validar con otras configuraciones.

### 12.3 Referencias del Datasheet

- Datasheet en DigiKey: `https://www.digikey.com/en/products/detail/nxp-usa-inc/PCF7953MTTC1AC2200/4020490`
- Tiene lado LF pasivo para cuando la bateria esta muerta
- ROM custom para codigo de cliente
- "The combination of LF challenge and UHF response delivers low power consumption and long battery life."
- Soluciones conocidas: solo reprogramar ECU del vehiculo para agregar/remover tags

### 12.4 Archivo BCM

- BCM: **GJ32-14F041-AB** (virgin file solicitado)
- Para Ford Transit 2023 con BCM reemplazado: se soluciono con FDRS y PMI (Module Programming Index)

---

## 13. Nissan - Transponder 125 kHz

### 13.1 Nissan Rogue 2014

- Transponder tiny de 125 kHz ubicado en la parte superior del remote
- En un caso practico se reporto un intento de lectura con PM3 RDV4 sin exito
- Como siguiente paso se planteo probar con la antena para implantes RFID (ferrite antenna)

> [!info] Estrategia sugerida
> La antena de ferrita (disenada originalmente para implantes) puede mejorar el acoplamiento con tags pequenos de tipo capsula. Colocar el transponder directamente sobre la antena es critico.

---

## 14. Volvo - EM4x70 / ID48

### 14.1 Volvos Antiguos (~2004-2008)

- Usan **EM4x70** que es sinonimo de **ID48 (Megamos)**
- Comandos Proxmark3 relevantes:

| Comando | Parametro | Descripcion |
|---|---|---|
| `lf em 4x70 info` | - | Info del tag EM4x70/ID48 Volvo |
| `lf em 4x70 read` | - | Lectura del tag |
| `lf em 4x70 write` | - | Escritura en tag |

> [!warning] Volvo Penta NO es automotriz
> Volvo Penta es motores marinos (para botes). Aunque comparte la marca Volvo, no pertenece al ambito automotriz. En un caso practico se confirmo que un Volvo de 2004 usa EM4x70.

---

## 15. Vehiculos Electricos - AusPost, BYD, Mercedes, Tesla

### 15.1 Comparativa de Credenciales

| Marca | Tipo de Credencial | Tecnologia | Precio Aprox. | Notas |
|---|---|---|---|---|
| Tesla | Tarjeta de acceso | Proprietario HF | ~A$30 | Disponible en dealership |
| BYD | Tarjeta de acceso | HF RFID | ~A$30 | Solo en dealership |
| Mercedes-Benz | RFID card para Wallbox | Probable DESFire | ~A$42 delivered | Para el cargador, no el auto |
| BMW | Service Card / Digital Key | DESFire EV2 | ~$20 USD | Solo 1 activa a la vez |

> [!tip] Coleccion de credenciales EV
> En la comunidad se ha reportado la practica de coleccionar tarjetas de multiples fabricantes EV para analisis comparativo de tecnologias (HF propietario, DESFire, etc.).

---

## 16. Antenas y Hardware Especializado

### 16.1 Antena de Ferrita (Ferrite Antenna)

| Uso | Descripcion |
|---|---|
| **Desarrollo original** | Optimizada para PM3 RDV4 con implantes RFID |
| **Disponibilidad** | Lab401: `https://lab401.com/en-de/collections/rfid-tools/products/proxrf-125khz-biochip-antenna` |
| **Aplicacion vehicular** | Funciona con tags Hitag (125 kHz) y capsulas de vidrio |
| **Resultado con PCF7953** | Instalada en PM3 RDV4 --> **sin exito** para JLR Hitag Pro (caso reportado en comunidad) |
| **Resultado con Nissan 2014** | Pendiente de prueba |

> [!warning] Sin garantias
> La antena de ferrita PUEDE mejorar la lectura de tags tipo capsula de vidrio, pero no hay garantias de que funcione con todos los transponders.

### 16.2 Antenas de Inmovilizador de Vehiculo

- Se puede extraer la antena del inmovilizador de un vehiculo
- Adaptadores CAN bus (clones de Cummins Inline 6/7) a 1/3 del precio son utiles para flashing de ECUs

### 16.3 Estrategia "Spoon"

> [!tip] Tecnicas de acoplamiento (hardware / llave propia)
> En el contexto de analisis de hardware sobre una llave propia, las tecnicas de acoplamiento documentadas en comunidad para mejorar la lectura de un transponder tipo capsula son: el uso de una "spoon" (cuchara electromagnetica) para concentrar el campo, y el ajuste fino de frecuencia (shifting) para optimizar el coupling. Extraer el transponder de su encapsulado es destructivo y solo aplica a hardware propio destinado a estudio.
> **Estado:** tecnicas de acoplamiento de hardware; aplica a llave/transponder propio.

---

## 17. Repropositos de Componentes Automotrices

### 17.1 Reproposito de Key Fob para Arcade

- En un caso practico se reporto la conversion de un remote de coche destruido en fob para juegos Bandai Namco:
 1. Se extrajo la bateria del remote
 2. Se inserto un chip CUID tag deconstruido dentro del remote
 3. Se usa como fob en juegos de racing del arcade

### 17.2 Antena de Inmovilizador como Badge System para PC

> [!warning] No trivial - no recomendado
> En la comunidad se planteo reutilizar la antena de inmovilizador como sistema de badge para login en PC.
> **Problemas identificados:**
> - RFID readers LF cuestan <$12 USD / HF <$40 USD -- mas baratos que debuggear hardware
> - Windows solo soporta FIDO2 para logon, requiere Azure AD (Entra)
> - Crear un bridge software para un tipo de credencial nuevo es muy complejo y un territorio practicamente inexplorado
> - Puede afectar negativamente la seguridad del PC

**Alternativas sugeridas:**
- YubiKey con PIN + badge number (hack sucio pero funcional)
- Obtener un RFID reader dedicado en vez de repurpose antena de coche
- Comenzar con hacer que un encendido de auto encienda el PC mecanicamente, luego agregar RFID

---

## 18. Car2Go y Free2move

- **car2go**: Servicio de carsharing ahora **extinto**
- **Free2move**: Posible sucesor con tarjeta de acceso similar
- Pregunta abierta si la Free2move access card es similar a lo que usaba car2go

---

## 19. Connected Car Consortium NFC Digital Keys

### 19.1 Especificacion

- **Digital Key Release 3.0**: `https://carconnectivity.org/digital-key-release-3-0-specification-download/`
- Disenado como **JavaCard applet**
- Puede permitir al dueno de la tarjeta hacer su propio secure pairing
- **Lucid Motors** podria estar usando este estandar para sus tarjetas llave

> [!warning] Licencia restrictiva
> En la comunidad se ha advertido que, para desarrollar un applet compatible, conviene no aceptar la licencia de la especificacion CCC, ya que puede imponer restricciones a implementaciones compatibles.
> **Estado:** observado en comunidad; verificar terminos de licencia actuales.

### 19.2 Ruta para Implant NFC

La ruta mas prometedora para hacer funcionar un implant NFC con un vehiculo:
1. Escribir un applet compliant con CCC en el implant
2. Disparar de algun modo el proceso de pairing del vehiculo
3. O: obtener la clave DESFire del vehiculo (si todas usan la misma clave o el KDF esta en el firmware)

---

## 20. Recursos, Papers y Herramientas Externas

### 20.1 Papers Academicos

| Recurso | URL | Descripcion |
|---|---|---|
| Stanford EE26N Assignment 5 | `https://web.stanford.edu/class/ee26n/Assignments/Assignment5.html` | Referencia sobre RFID |
| RKE Evolution Paper (2025) | `https://arxiv.org/pdf/2505.02713` | Paper completo sobre evolucion de RKE, ataques a sistemas legacy, NFC en vehiculos. One-stop-shop con punteros a papers de ataques publicados |

### 20.2 Herramientas de Terceros

| Herramienta | Uso | Notas |
|---|---|---|
| XHorse Keytool Lite / VVDI Bee | Clonado de llaves, ID48 96-bit | Sistema de creditos (100 pts para 96-bit) |
| XHorse Keytool Mini | Clonado de llaves, ID48 96-bit | Mas capacidad que Lite |
| Autel KM100 | Generacion de blanks, simulacion | No tiene calculo online |
| NFC TagInfo by NXP (Android) | Analisis completo de tags NFC | Recomendado sobre iOS para analisis detallado |
| NFC Tools (iOS) | Lectura basica NFC | Menos detallado que TagInfo NXP |
| FDRS (Ford Diagnostic Resource Server) | Diagnostico y PMI Ford | Usado para BCM replacement en Transit 2023 |
| GNU Radio + Raptor Capture | Captura y analisis RF vehicular | gr-reveng necesita Docker (Python2 legacy) |
| Flipper Zero | Lectura rapida de tags | Lee 44/48 paginas en MFU C |
| HackRF One | Captura/transmision RF | Funciona a 125 kHz con antena correcta |
| Adapters CAN bus (clones Cummins) | Flashing de ECUs | 1/3 del precio del Cummins Inline 6/7 |

### 20.3 Comunidades y Eventos

| Comunidad/Evento | Notas |
|---|---|
| RF Hackers Sanctuary | Mejor lugar para preguntas de RF avanzado |
| DEFCON - RF Village | Presentaciones sobre PKE/relay attacks. Pruebas de passive entry con Proxmark |
| ShmooCon | Demostraciones de extraccion de datos de passive entry key fobs con Proxmark |

---

## 21. Troubleshooting

### 21.1 Tabla de Problemas y Soluciones

| #   | Problema                                                   | Solucion                                                                                                                                                                     |
| --- | ---------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | No se puede leer transponder de inmovilizador con PM3 RDV4 | Extraer el transponder del key fob (destructivo), usar antena de ferrita, colocar directamente sobre la antena, ajustar frecuencia (shifting)                                |
| 2   | PCF7953 (Hitag Pro / ID49) no se lee con PM3               | **No soportado** por PM3. PM3 solo soporta Hitag S, Hitag mu, Hitag 2. Unica opcion conocida: reprogramar ECU                                                                |
| 3   | Antena de ferrita no mejora lectura de JLR                 | Hitag Pro es un protocolo diferente no implementado en firmware PM3. La antena mejora coupling pero no resuelve la falta de soporte de protocolo                             |
| 4   | No se puede clonar BMW Service Card (DESFire EV2)          | **No existen magic tags DESFire**. Primero sniffar trafico tarjeta-reader. Si BMW no implementa cifrado correctamente, copiar UID podria funcionar. Sin solucion confirmada. |
| 5   | HackRF no transmite a 125 kHz                              | Usar antena bien afinada. HackRF original funciona; clones chinos pueden fallar. Confirmado en comunidad que funciona correctamente con antena adecuada                      |
| 6   | gr-reveng no compila                                       | Escrito en Python2 legacy. Se recomienda crear un **Docker container** para compilar                                                                                         |
| 7   | Tarjeta EV MFU C no se autentica                           | Password por defecto NXP: `BREAKMEIFYOUCAN!`. Confirmado con PM3                                                                                                             |
| 8   | ID48 96-bit no se puede clonar con Keytool Lite            | Informacion contradictoria en el dispositivo. Se necesitan 100 puntos (creditos) para calculo 96-bit. Considerar Keytool Mini que soporta 96-bit                             |
| 9   | BCM reemplazado en Ford Transit 2023                       | Usar FDRS y hacer PMI (Module Programming Index). La llave proporcionada no giraba la cerradura (HU101), BCM fue reemplazado                                                 |
| 10  | Nissan Rogue 2014 no se lee con PM3 RDV4                   | Pendiente. Intentar con antena de ferrita para implantes. Transponder tiny en parte superior del remote                                                                      |
| 11  | Tag LF de alquiler en Korea del Sur no identificado        | Probablemente para sistema de gestion de llaves (key management) o check-in. No se encontro reader en el vehiculo                                                            |
| 12  | Tarjeta de parking es MFC UID-only                         | Desilusionante pero comun. Parking decommissionado usaba UID-only + magstripe. Crown Casino usa magstripe para parking                                                       |

### 21.2 Matriz de Lectura por Tipo de Tag

| Tag | PM3 RDV4 (antena estandar) | PM3 RDV4 (antena ferrita) | HackRF | Notas |
|---|---|---|---|---|
| Hitag2 | Si | Si | Si (125 kHz) | Soportado nativamente |
| Hitag S / mu | Si | Si | - | Soportado nativamente |
| Hitag Pro / PCF7953 | No | No | - | Protocolo no implementado |
| EM4x70 / ID48 | Si | Mejor | - | `lf em 4x70` |
| DESFire EV2 (BMW) | Si (lectura UID/info) | N/A | N/A | No se puede clonar (no hay magic tags) |
| AWID (Zipcar) | Si | - | - | `lf awid` |
| MFU C (BP Charge) | Si | - | - | Password NXP por defecto |

---

## 22. Comandos Proxmark3 Relevantes

### 22.1 Comandos LF (125 kHz) - Inmovilizador

| Comando | Parametro | Descripcion |
|---|---|---|
| `lf hitag info` | - | Informacion del tag Hitag detectado |
| `lf hitag read` | - | Lectura basica de tag Hitag |
| `lf hitag sniff` | - | Captura pasiva de trafico Hitag2 |
| `lf hitag write` | - | Escritura en tag Hitag |
| `lf em 4x70 info` | - | Informacion de tag EM4x70 (ID48/Volvo) |
| `lf em 4x70 read` | - | Lectura de tag EM4x70 |
| `lf em 4x70 write` | - | Escritura en tag EM4x70 |
| `lf search` | - | Busqueda automatica de tipo de tag LF |
| `lf awid read` | - | Lectura de tag AWID (Zipcar/GoGet) |
| `lf awid clone` | - | Clonado de tag AWID |

### 22.2 Comandos HF (13.56 MHz) - Tarjetas de Acceso

| Comando | Parametro | Descripcion |
|---|---|---|
| `hf search` | - | Busqueda automatica de tipo de tag HF |
| `hf mfu info` | - | Informacion de MIFARE Ultralight |
| `hf mfu read` | - | Lectura de MIFARE Ultralight |
| `hf mfu write` | - | Escritura en MIFARE Ultralight |
| `hf mf info` | - | Informacion de MIFARE Classic |
| `hf mf read` | - | Lectura de MIFARE Classic |
| `hf 14a info` | - | Informacion de tag ISO 14443-A (DESFire etc.) |
| `hf mfdes info` | - | Informacion detallada de MIFARE DESFire |

### 22.3 Comandos de Sniffing

| Comando | Parametro | Descripcion |
|---|---|---|
| `hf sniff` | - | Captura pasiva de trafico HF |
| `lf hitag sniff` | - | Captura pasiva de trafico Hitag2 |
| `hf 14a sniff` | - | Captura pasiva de trafico ISO 14443-A |

### 22.4 Secuencia Tipica para Analisis de Inmovilizador

```
# 1. Identificar el tipo de tag
lf search

# 2. Si es Hitag2
lf hitag info
lf hitag read

# 3. Si es EM4x70 / ID48 / Megamos (Volvo antiguos)
lf em 4x70 info
lf em 4x70 read

# 4. Sniffar trafico para obtener uid/Nr/Ar tuples
lf hitag sniff

# 5. Si es HF (tarjetas de acceso vehicular)
hf search
hf 14a info
hf mfdes info
```

### 22.5 Secuencia para Tarjeta EV MFU C

```
# 1. Identificar
hf search

# 2. Info del tag MFU
hf mfu info

# 3. Autenticar con password NXP por defecto
hf mfu auth -k BREAKMEIFYOUCAN!

# 4. Leer paginas
hf mfu read
```

---

## Crosslinks

- [[Proxmark3 Comandos LF]] - Referencia completa de comandos LF
- [[Proxmark3 Comandos HF]] - Referencia completa de comandos HF
- [[Hitag2]] - Protocolo Hitag2 en detalle
- [[MIFARE DESFire]] - Analisis de DESFire EV1/EV2/EV3
- [[MIFARE Ultralight]] - MFU y variantes C
- [[MIFARE Classic]] - MFC 1K y variantes
- [[AWID]] - Protocolo AWID para LF
- [[EM4x70]] - Protocolo EM4x70 / Megamos
- [[Inmovilizador Automotriz]] - Conceptos generales de inmovilizadores
- [[PKE - Passive Keyless Entry]] - Relay attacks y PKE
- [[Connected Car Consortium]] - Digital Key 3.0
- [[Tarjetas de Carga EV]] - Credenciales de carga electrica
- [[Troubleshooting Proxmark3]] - Guia general de troubleshooting
- [[Antenas RFID]] - Antenas de ferrita y especializadas
- [[Carsharing RFID]] - Zipcar, GoGet, Modo, etc.
- [[BMW Digital Key]] - Analisis detallado de BMW DESFire
- [[Lucid Motors Key]] - Analisis de DESFire con AES
- [[JLR Hitag Pro]] - PCF7953 y limitaciones
- [[XHorse Keytool]] - ID48 96-bit y creditos
- [[HackRF para RFID]] - Uso de HackRF a 125 kHz