---
title: EMV - Europay Mastercard Visa
aliases:
 - EMV
 - EMVChip
 - Chip and PIN
 - Contactless Payment
 - Payment Cards
 - Credit Card NFC
 - #emv
tags:
 - EMV
 - payment
 - smartcard
 - Proxmark3
 - NFC
 - security
 - relay-attack
 - contactless
date: 2026-06-08
---

# EMV - Contactless Payment & Smartcard Research

> [!abstract] Resumen
> Documento de referencia sobre tarjetas de pago EMV (contact y contactless) basado en investigacion y discusiones de comunidad. Cubre comandos Proxmark3, modos standalone (hf_msdsal, hf_reblay), lectura de tarjetas, tokenizacion (FPAN/DPAN), ataques relay y downgrade, EMV-CAP, wearables de pago, terminales POS de testing y troubleshooting.

> [!warning] Uso responsable
> Esta nota documenta investigación defensiva sobre sistemas RFID/NFC, stored value, DRM y modelos de amenaza. No debe usarse para manipular saldos, evadir pagos, clonar credenciales de terceros ni obtener beneficio económico. Las pruebas deben realizarse solo con material propio, laboratorio o autorización explícita.

---

## Tabla de Contenidos

- [[#1. Fundamentos EMV]]
- [[#2. Comandos Proxmark3 para EMV]]
- [[#3. Modo Standalone hf_msdsal (Salvador Mendoza)]]
- [[#4. Modo Standalone hf_reblay (Relay Bluetooth)]]
- [[#5. Lectura de tarjetas EMV con Proxmark3]]
- [[#6. Google Pay / Apple Pay y EMV]]
- [[#7. Ataques Relay en EMV]]
- [[#8. Clonacion y Emulacion de EMV - Por que NO es posible]]
- [[#9. Transacciones EMV - Funcionamiento interno]]
- [[#10. SDA vs DDA vs CDA]]
- [[#11. EMV-CAP (Chip Authentication Program)]]
- [[#12. Wearables y Pagos NFC (FIDESMO, Paycelet)]]
- [[#13. Terminales POS y Entornos de Testing]]
- [[#14. Biometria en tarjetas EMV]]
- [[#15. ATS/ATR en el contexto Contactless]]
- [[#16. Tokenizacion y DPAN]]
- [[#17. Herramientas y Recursos Externos]]
- [[#18. Investigadores y Referencias Academicas]]
- [[#19. Troubleshooting EMV en Proxmark3]]

---

## 1. Fundamentos EMV

EMV (Europay, Mastercard, Visa) es el estandar global para tarjetas de pago con chip. Las tarjetas EMV son **JavaCards** cifradas y no han sido rotas criptograficamente. El chip EMV ejecuta applets (aplicaciones) que gestionan la autenticacion y las transacciones.

> [!info] Dato clave
> Las tarjetas EMV exponen sin cifrar unicamente el numero de tarjeta (PAN) y la fecha de expiracion. El CVV, direccion de facturacion y claves privadas **no** son accesibles. La autenticacion implica que tanto terminal como tarjeta prueban poseer los mismos secretos, pero nunca se intercambian dichos secretos.

**Conceptos fundamentales:**

- **AID (Application Identifier)**: Identifica la aplicacion de pago en la tarjeta (ej: Visa `A0000000031010`, Mastercard `A0000000041010`)
- **PAN (Primary Account Number)**: Numero de tarjeta
- **ARQC (Authorization Request Cryptogram)**: Generado por la tarjeta para transacciones online
- **TC (Transaction Certificate)**: Generado para transacciones offline aprobadas
- **AAC (Application Authentication Cryptogram)**: Generado para transacciones denegadas
- **CID (Cryptogram Information Data)**: Indica el tipo de cryptograma (`80` = ARQC, `40` = TC)
- **AFL (Application File Locator)**: Tag `94`, indica cuantos SFI contiene y cuantos registros cada uno
- **GPO (Get Processing Options)**: Comando que inicia el procesamiento de la transaccion
- **SFI (Short File Identifier)**: Identificador de archivo corto en la tarjeta

**Interfaces de comunicacion:**

- **Contactless (T=CL)**: Via NFC, ISO 14443 A/B
- **Contact**: Via chip (pines metalicos), ISO 7816

> [!tip] Datos legibles sin cifrado
> Con Proxmark3 se pueden leer: numero de tarjeta (PAN), fecha de expiracion, nombre del titular (si el emisor lo expone), historial de transacciones almacenadas, etiqueta de la aplicacion, idioma preferido, codigo de pais del emisor.

---

## 2. Comandos Proxmark3 para EMV

### Comandos principales

| Comando | Descripcion |
|---------|-------------|
| `emv search` | Busca AIDs disponibles en la tarjeta |
| `emv search -s` | Busca AIDs y ejecuta seleccion |
| `emv search -st` | Busca AIDs, selecciona y ejecuta GPO |
| `emv select -sk <AID>` | Selecciona una aplicacion por AID |
| `emv readrec -k <SFI><REC>` | Lee un registro de la tarjeta |
| `emv readrec -kt <SFI><REC>` | Lee registro con decodificacion TLV |
| `emv gpo` | Ejecuta Get Processing Options |
| `emv exec` | Ejecuta una transaccion EMV contactless completa |
| `emv exec -s` | Ejecuta transaccion con seleccion previa |
| `emv exec -sat` | Ejecuta transaccion completa (select + GPO + auth) |
| `emv scan -satc` | Escaneo completo, genera archivo JSON |
| `emv reader` | Lectura rapida de datos de la tarjeta |
| `emv reader -v` | Lectura verbose con decodificacion de transacciones almacenadas |
| `emv list` | Muestra el trace de la ultima sesion EMV |
| `emv -h` | Muestra la ayuda completa |

### Flags y parametros

| Flag | Parametro | Descripcion |
|------|-----------|-------------|
| `-s` | | Selecciona la aplicacion (SELECT) |
| `-k` | | Mantiene campo activo (keep field on) |
| `-t` | | Decodifica TLV en la salida |
| `-a` | | Ejecuta autenticacion |
| `-c` | | Canal (contact/contactless) |
| `-d` | `<hex APDU>` | Datos APDU hexadecimales a enviar |
| `-st` | | Combinacion: selecciona + GPO |

### Comandos APDU directos (alternativa cuando emv falla)

Cuando los comandos `emv` nativos no mantienen el campo activo, se pueden usar APDUs directos:

```
hf 14a apdu -sk -d 00A404000E325041592E5359532E444446303100 # SELECT PPSE
hf 14a apdu -d 80A80000028300 # GPO
```

> [!warning] Comportamiento en firmware reciente
> En builds recientes del \x00FW\x00, el campo RF no se mantiene activo entre comandos `emv`. El flag `-k` puede no persistir. Usar `hf 14a apdu -sk` como workaround para activar y mantener el campo.

### Flujo tipico de lectura EMV

```
# Paso 1: Buscar aplicaciones en la tarjeta
emv search

# Paso 2: Seleccionar una aplicacion
emv select -sk A0000000031010

# Paso 3: Leer registros con TLV decode
emv readrec -kt 0101

# Alternativa: Scan completo
emv scan -satc

# Alternativa: Lectura rapida con transacciones
emv reader -v
```

### Lectura de tarjetas ISO 14443-B (EMV 14b)

Para tarjetas EMV que usan ISO 14443-B en vez de 14443-A:

```
# Verificar que es 14b
hf 14b reader

# Buscar AIDs en modo contactless
emv search -st
```

Ejemplo de salida `hf 14b reader`:

```
[+] UID : A4 A9 07 1D
[+] ATQB : 00 00 00 00 80 71 A5
[+] CHIPID : 00
[+] App Data: 00 00 00 00
[+] Protocol: 80 71 A5
[+] Max Frame Size: 128 bytes
[+] Protocol Type: Protocol is compliant with ISO/IEC 14443-4
[+] Frame Wait Integer: 10 - 32768 ETUs | 309248 us
```

---

## 3. Modo Standalone hf_msdsal (Salvador Mendoza)

El modo standalone `hf_msdsal` es un modo de operacion del Proxmark3 que permite leer tarjetas Visa sin necesidad de un cliente conectado.

### Funcionalidad

- **Modo Reader**: Lee datos de tarjetas Visa contactless
- **Modo Emulacion**: Emula los datos leidos contra un terminal POS

### Detalles tecnicos

- Originalmente solo intentaba leer SFI 1, registro 1: `uint8_t sfi[5] = {0x00, 0xb2, 0x01, 0x0c, 0x00};`
- Salvador Mendoza mejoro el codigo para usar el tag `94` (AFL) de la respuesta anterior, lo que permite manejar multiples SFIs y registros
- Solo funciona con tarjetas **Visa**

### Mejoras implementadas

1. **Soporte para multiples SFIs**: Usa el AFL (tag 94) para determinar cuantos SFI y registros existen
2. **Delay tras emulacion**: Se agrego un delay despues de cada emulacion para evitar crash del reader y emulacion prematura
3. **Cambio de estado**: Despues de emulacion, cambia a modo lectura en vez de seguir enviando datos
4. **Ahorro de bateria**: `FpgaWriteConfWord(FPGA_MAJOR_MODE_OFF)` y `LED_D_OFF()` en modo polling para no mantener el campo HF activo constantemente

### Codigo relevante

```c
// Delay entre emulaciones - usar SpinDelay(2000) en vez de loop
SpinDelay(2000);

// Ahorro de bateria en modo polling
FpgaWriteConfWord(FPGA_MAJOR_MODE_OFF);
LED_D_OFF();
```

### Referencia

- Repositorio: `armsrc/Standalone/hf_msdsal.c`
- Writeup de Salvador: https://salmg.net/2020/04/24/hf_msdsal-new-proxmark-standalone-mode/
- Compilar con \x00REPO\x00 (no el fork personal de Salvador)



---

## 4. Modo Standalone hf_reblay (Relay Bluetooth) - Referencia de investigacion

El modo standalone `hf_reblay` es una **referencia de investigacion** sobre relay EMV via Bluetooth. Se documenta aqui para entender el modelo de amenaza y motivar las protecciones anti-relay (ver §7 y el paper "Practical EMV Relay Protection"), no como guia de montaje operativo.

> [!danger] Uso legitimo unicamente
> Retransmitir transacciones contra una tarjeta o terminal ajeno sin consentimiento es **fraude** y constituye delito. Este material existe para analizar la defensa (deteccion de relay por latencia/RTT). No lo ejecutes contra tarjetas o terminales que no sean tuyos en un entorno de laboratorio controlado.

### Como funciona el relay (modelo de amenaza)

Conceptualmente, un relay interpone un canal de larga distancia entre la tarjeta y el terminal, de modo que ambos creen estar en proximidad cuando no lo estan:

```
TARJETA <--> lado-tarjeta <--> canal (Bluetooth) <--> lado-terminal <--> POS
```

El interes defensivo es que este reenvio **introduce latencia adicional** detectable: es justamente lo que explotan las contramedidas de Relay Protection basadas en tiempos de respuesta (RTT).

### Archivos de referencia

- Firmware standalone: `armsrc/Standalone/hf_reblay.c`
- Scripts asociados en `tools/` (lectura/emulacion)

Estos artefactos se citan como objeto de estudio del protocolo; el detalle de orquestacion operativa (configuracion de telefono, formato exacto de retransmision) se omite intencionadamente.

### Errores de compilacion conocidos

```
error: 'RESP_INDEX_ATQA' undeclared
error: 'RESP_INDEX_UIDC1' undeclared
error: 'RESP_INDEX_SAKC1' undeclared
error: 'RESP_INDEX_RATS' undeclared
```

**Solucion**: Compilar usando el repositorio oficial \x00REPO\x00 (no el fork personal de Salvador). Los headers `iso14443a.h` estan correctos en el repo oficial.

### Referencias de protocolo (estudio del MITM de APDUs)

Para entender como se modela la intercepcion de APDUs a nivel de protocolo:

- apdu-intercept (estudio de MITM APDU): https://github.com/julijonas/apdu-intercept
- Dispatch de APDUs en simtrace2: https://github.com/osmocom/simtrace2/blob/master/host/lib/apdu_dispatch.c
- NFCGate (framework academico de captura/relay NFC): https://github.com/nfcgate/nfcgate

> [!info] Nota arquitectonica
> El modo standalone no necesita el cliente PM3, pero requiere un componente que dialogue con el firmware para mover APDUs. Se indica como detalle de arquitectura del protocolo, no como receta de despliegue.

---

## 5. Lectura de tarjetas EMV con Proxmark3

### Datos que se pueden obtener

| Dato | Tag TLV | Disponible sin cifrado |
|------|---------|----------------------|
| PAN (numero de tarjeta) | `5A` | Si (BCD en Track 2) |
| Fecha de expiracion | `5F24` | Si |
| Nombre del titular | `5F20` | Depende del emisor (opcional) |
| Etiqueta de aplicacion | `50` | Si |
| Idioma preferido | `5F2D` | Si |
| Codigo de pais del emisor | `5F55` | Si |
| AID | `84` | Si |
| Transacciones almacenadas | `70` / `9F4F` | Depende de la tarjeta |
| Prioridad de aplicacion | `87` | Si |
| IIN (Issuer Identification Number) | `42` | Si |

### Transacciones almacenadas

El comando `emv reader -v` intenta extraer y decodificar transacciones almacenadas en la tarjeta:

- Funciona en ambos canales: contact y contactless
- Decodifica moneda usando lookup ISO 4217
- El campo CID indica tipo: `80` = ARQC, `40` = TC
- El primer byte del tipo de transaccion: `00` = retiro ATM, `01` = pago POS

> [!warning] Cuidado con tarjetas activas
> No ejecutar demasiadas veces comandos EMV en tarjetas activas. El contador de transacciones (ATC) incrementa y debe estar sincronizado con el backend. Exceso de pruebas puede bloquear la applet en la tarjeta (reportado con Mastercard en Google Pay).

### Lectura de numero de tarjeta (PAN)

El PAN esta codificado como BCD (Binary-Coded Decimal) en los datos Track 2. Se puede interpretar directamente como digitos decimales sin conversion adicional.

```
# Ejemplo de salida
[=] --70[28] 'READ RECORD Response Message Template':
[=] --5a[08] 'Application Primary Account Number (PAN)':
```

### Idioma preferido

El tag `5F2D` (Language Preference) contiene codigos de 2 letras concatenados:
- `esptenfr` = espanol, portugues, ingles, frances

### Ejemplo completo de `emv search -st`

```
pm3 --> emv search -st
[=] Selected channel... CONTACTLESS (T=CL)
[+] A0000000043060
[=] -------------------- TLV decoded --------------------
[=] --6f[42] 'File Control Information (FCI) Template':
[=] --84[07] 'Dedicated File (DF) Name':
[=] 00: A0 00 00 00 04 30 60
[=] --a5[37] 'File Control Information (FCI) Proprietary Template':
[=] --50[07] 'Application Label': 'Maestro'
[=] --87[01] 'Application Priority Indicator': 01
[=] --5f2d[04] 'Language Preference': 'fren'
[=] --bf0c[21] 'FCI Issuer Discretionary Data':
[=] --5f55[02] 'Issuer Country Code (alpha2)': 'BE'
[=] --42[03] 'Issuer Identification Number (IIN)': 67 03 04
[=] --9f0a[08] 'Application Selection Registered Proprietary Data':
[=] 00: 00 01 05 01 00 00 00 00
[=] --df07[09] 'Offline checks mandated': BKS056008
[+] Search completed.
```

---

## 6. Google Pay / Apple Pay y EMV

### Diferencias con tarjetas fisicas

- Google Pay / Apple Pay **no clonan** la tarjeta fisica. Proporcionan tarjetas virtuales (tokens) de un solo uso que se facturan a la tarjeta original
- El comercio **nunca** ve la tarjeta real ni el nombre del usuario

### Tokenizacion y DPAN

| Concepto | Descripcion |
|----------|-------------|
| **FPAN** | Funding PAN - Numero de tarjeta original (fisica) |
| **DPAN** | Device PAN - Numero de tarjeta virtual asociado al dispositivo |
| **Token** | DPAN con validez de 5-10 anos desde su generacion |
| **Deanonimizacion** | Proceso por el cual comercios pueden vincular DPAN con FPAN |

> [!warning] Mito comun desmentido
> **Los wallets moviles NO randomizan el PAN en cada transaccion**. El DPAN es estatico para cada par dispositivo+tarjeta. Este es un efecto Mandela: la gente cree recordar que se menciono "numeros aleatorios" en los anuncios de 2014-2015, pero en realidad se referia a los cryptogramas dinamicos y CVVs dinamicos del chip vs magstripe.

### Lectura de Google Pay / Apple Pay con PM3

- En el cliente PM3 se agrego soporte para Google Pay / Apple Pay en los comandos EMV
- Se pueden leer con `emv search` y `emv exec`
- Los dispositivos moviles se retiran despues de unos pocos selects fallidos de AID

### Apple Pay Express Transit (hallazgo de investigacion - Timur Yunusov)

Hallazgo publico documentado por Timur Yunusov (Payment Village). Se presenta como vulnerabilidad analizada, no como procedimiento:

- El modo "Express Transit" de Apple Pay esta disenado para pagar sin desbloqueo/autenticacion del usuario (por usabilidad en transporte). La investigacion mostro que, combinado con un fallo de validacion, podia derivar en pagos fuera del contexto de transporte y sin limite.
- Causa raiz analizada: el applet Visa no comprobaba que el MCC (Merchant Category Code) correspondiera a la categoria Transit, de modo que un terminal que se presentaba como lector de transporte podia obtener una autorizacion.

> [!info] Marco defensivo
> La leccion es de diseno: un modo "sin autenticacion" debe anclarse criptografica o contextualmente a la categoria de comercio. La mitigacion correcta es del lado del esquema/emisor (validar MCC y contexto). No se describe el montaje de excitacion del telefono ni el acercamiento al terminal porque eso seria operativa de abuso.

### Deteccion de root en wallets (contexto defensivo)

Las apps de wallet (p. ej. Google Pay) incorporan deteccion de dispositivos rooteados/comprometidos como **control de seguridad** para reducir el riesgo de manipulacion del entorno NFC. Es relevante como medida de hardening del cliente; este documento no cubre tecnicas para evadir dichos controles.

---

## 7. Ataques Relay en EMV

### Que es un ataque relay

Un ataque relay redirige la comunicacion NFC entre la tarjeta y el terminal a traves de un canal intermedio (Bluetooth, WiFi, Internet), permitiendo que la tarjeta y el terminal esten en ubicaciones fisicas diferentes.

```
CARD <--NFC--> Dispositivo_A <--BT/WiFi--> Dispositivo_B <--NFC--> POS/ATM
```

### Herramientas de relay

| Herramienta | Descripcion | URL |
|------------|-------------|-----|
| NFCGate | Framework de relay NFC para Android (requiere root) | https://github.com/nfcgate/nfcgate |
| hf_reblay | Modo standalone PM3 para relay via Blueshark | Incluido en \x00FW\x00 |
| EMV Relay Server | Servidor de relay para uso con PM3 | https://gitlab.com/relays/server |
| PM3 Relay Firmware | Firmware modificado para relay | https://gitlab.com/relays/proxmark_transport_firmware/ |
| NFCProxy | APKs para Card/Terminal emulator | https://gitlab.com/relays/nfcproxy |
| apdu-intercept | Interceptor APDU para MITM | https://github.com/julijonas/apdu-intercept |

### Relay via Bluetooth con PM3 (modelo de amenaza)

A nivel conceptual, un relay con PM3 + Blueshark usa un firmware standalone en el lado tarjeta, un canal Bluetooth y un componente en el lado terminal para reenviar APDUs entre la tarjeta y el POS. Lo relevante para la defensa es que **este reenvio anade latencia**, que es precisamente lo que detectan las contramedidas de Relay Protection. El detalle de orquestacion operativa se omite intencionadamente; ejecutarlo contra una tarjeta o terminal ajeno es fraude.

### Protecciones contra relay

- **Relay Protection** (tiempos de respuesta): Verifica que la latencia sea consistente con comunicacion directa
- **CDA** (Combined DDA/Application Cryptogram): Mas seguro que SDA/DDA
- **Verificacion de UID**: Algunas tarjetas Visa verifican que el UID emulado coincida
- **Verificacion ATS**: Los ATMs pueden verificar el ATS (Answer to Select)

### ATS y Relay

> [!info] ATS en el contexto de relay
> El ATS (Answer to Select) es el equivalente contactless del ATR (Answer to Reset) de las tarjetas de contacto. Algunos ATMs verifican el ATS para detectar relay.

**ATS de dispositivos moviles (Pixel/iPhone):**
```
[+] ATS: 05 78 80 70 02
 05 TL length is 5 bytes
 78 T0 TA1 present, TB1 present, TC1 present, FSCI=8 (FSC=256)
 80 TA1 different divisors NOT supported
 70 TB1 SFGI=0, FWI=7 (FWT=524288/fc)
 02 TC1 NAD NOT supported, CID supported
```

**ATS de Curve Mastercard:**
```
[+] ATS: 13 78 80 72 02 (80 31 80 66 XX XX XX XX XX XX 83 00 90 00)
 13 TL length is 19 bytes
 78 T0 TA1 present, TB1 present, TC1 present, FSCI=8
 80 TA1 divisors NOT supported
 72 TB1 SFGI=2, FWI=7
 02 TC1 NAD NOT supported, CID supported
```

**ATS de Revolut Maestro (NO emulable):**
```
[+] ATS: 14 78 00 71 02 (XX XX XX XX XX XX XX XX 00 00 00 00 00 00 00)
 00 TA1 different divisors ARE supported <-- No sigue spec EMV
 71 TB1 SFGI=1, FWI=7 <-- Diferente
```

> [!warning] Limitacion de emulacion ATS
> En Android, los bytes TA1, TB1 del ATS se configuran por firmware NFC y **no se pueden modificar** a nivel de software, ni siquiera con root. Los Historical Bytes y TB1 si son mutables con privilegios. Algunas tarjetas (como Revolut Maestro) usan valores de ATS que no se pueden emular desde un telefono.

### PINATA - PIN Automatic Try Attack

Salvador Mendoza presento en DEF CON 29 la herramienta PINATA para ataques de fuerza bruta de PIN:

- White paper: https://media.defcon.org/DEF%20CON%2029/DEF%20CON%2029%20presentations/Salvador%20Mendoza%20-%20PINATA-%20PIN%20Automatic%20Try%20Attack.pdf

---

## 8. Clonacion y Emulacion de EMV - Por que NO es posible

> [!danger] NO es posible clonar tarjetas EMV
> Las tarjetas EMV son JavaCards cifradas que contienen claves privadas no extraibles. No existe "magic card" para EMV. No hay emulador de EMV en el Proxmark3.

### Razones tecnicas

1. **Claves privadas no extraibles**: Las claves estan dentro del chip y no se pueden leer
2. **Criptogramas dinamicos**: Cada transaccion genera un cryptograma unico (ARQC) usando claves que no salen del chip
3. **Contador de transacciones (ATC)**: Incrementa y debe sincronizarse con el backend
4. **Certificados de CA**: La verificacion involucra certificados de la CA del emisor
5. **Proteccion contra fuerza bruta**: Las tarjetas modernas tienen contadores que bloquean tras ~66 ataques exitosos (especifico Mastercard)

### Que SI se puede hacer

- Leer datos no cifrados (PAN, expiracion, nombre si esta disponible)
- Leer transacciones almacenadas
- Analizar la estructura TLV de respuestas
- Realizar relay attacks (con tarjeta fisica presente)
- Testear contra terminales de desarrollo

### Que NO se puede hacer

- Clonar una tarjeta EMV funcional
- Emular una tarjeta EMV que procese transacciones
- Extraer claves privadas
- Generar criptogramas validos sin la tarjeta

### Sobre X2 EMV y herramientas similares

- X2 EMV es un software mencionado en el contexto de "clonacion EMV"
- Funciona con ACR122 y tarjetas JCOP40
- No debe confundirse con una solucion completa - requiere circunstancias especificas
- El downgrade attack (MSD/SDA) es teoricamente posible en configuraciones legacy

### Downgrade Attack (EMV)

- Los ataques de downgrade explotan la caida de EMV a MSD (Magnetic Stripe Data)
- Funciona solo en tarjetas/configuraciones legacy que aun soportan MSD
- Los terminales modernos y tarjetas recientes no son vulnerables
- Articulo: https://duo.com/decipher/criminals-find-a-way-to-clone-emv-cards

---

## 9. Transacciones EMV - Funcionamiento interno

### Flujo de una transaccion contactless

```
1. SELECT PPSE (Proximity Payment System Environment)
2. SELECT AID (seleccionar aplicacion de pago)
3. GPO (Get Processing Options)
4. READ RECORD (leer datos de la tarjeta)
5. Generacion de criptograma (ARQC para online, TC para offline)
6. Verificacion (online con el emisor, o offline)
7. Completion
```

### Comando `emv exec`

El comando `emv exec -satc` ejecuta una transaccion EMV completa:
- Simula una transaccion de monto 100
- Nombre del merchant: "proxmark3rdv4"
- **Es completamente local** - no se conecta a ningun banco ni red
- La tarjeta genera un criptograma, pero no se envia a ningun lado
- **NO afecta la tarjeta** de forma permanente (solo incrementa ATC)
- **NO transfiere dinero** a nadie

> [!info] Que hace realmente `emv exec`
> El PM3 pide a la tarjeta que firme una transaccion con su clave privada. El resultado es un criptograma local. El PM3 no tiene interfaz de red para contactar al banco. Es equivalente a lo que hace un terminal offline antes de conectar.

### Datos sellados por el criptograma

Segun documentacion IBM (CSNBEAC/CSNEEAC):

```
CALL CSNBEAC(
 return_code, reason_code, exit_data_length, exit_data,
 rule_array_count, rule_array,
 issuer_master_key_identifier_length, issuer_master_key_identifier,
 issuer_ARPC_master_key_identifier_length, issuer_ARPC_master_key_identifier,
 pan_length, pan, pan_seq_number,
 cryptogram_info_length, cryptogram_info,
 atc, arc_or_csu, arqc, arpc,
 unpredictable_number,
 optional_data1_length, optional_data1,
 reserved2_length, reserved2)
```

### Contador de transacciones (ATC)

- Incrementa con cada operacion EMV
- Debe estar sincronizado con el backend del banco
- Si cambia drasticamente entre transacciones online, puede activar medidas de proteccion
- Exceso de pruebas puede bloquear la applet (reportado con Mastercard en Google Pay)

### CTQ (Card Transaction Qualifiers)

- Contiene flag CDCVM (Consumer Device CVM)
- En relay attacks, el CTQ puede ser forjado ya que no esta sellado en el criptograma
- El terminal verifica el CDCVM para determinar si se requiere autenticacion del usuario

---

## 10. SDA vs DDA vs CDA

| Metodo | Descripcion | Seguridad | Vulnerable a relay? |
|--------|-------------|-----------|---------------------|
| **SDA** | Static Data Authentication | Baja - datos estaticos | Si, emulable |
| **DDA** | Dynamic Data Authentication | Media - desafio dinámico | Si, con relay |
| **CDA** | Combined DDA/Application Cryptogram | Alta - criptograma combinado | Dificil |

> [!tip] Emulacion SDA
> En discusiones de comunidad se planteo si emular SDA con un Chameleon o PM3 podria funcionar. La hipotesis tecnica respondida fue que probablemente si, siempre que el emisor no fuerce CDA. Los terminales legacy en algunos paises aun aceptan SDA.
>
> **Estado:** hipotesis tecnica; pendiente de validar.

---

## 11. EMV-CAP (Chip Authentication Program)

EMV-CAP es un protocolo usado para autenticacion bancaria online (generacion de codigos de autenticacion usando la tarjeta de chip).

### Herramientas

- **EMV-CAP Python**: https://github.com/doegox/EMV-CAP (GPL3+, original de Jean-Pierre Szikora)
- Porte a Python3 (con fix de divisores `//` en vez de `/`): https://github.com/zoobab/EMVCAP
- Solo funciona por interfaz **contact** (no contactless)

> [!warning] Seguridad de EMV-CAP
> Si se puede interceptar un criptograma de una operacion M2, se puede firmar cualquier transaccion. Ejecutar esto en un servidor via WebUSB seria una mala idea de seguridad.

---

## 12. Wearables y Pagos NFC (FIDESMO, Paycelet)

### FIDESMO

FIDESMO es una empresa sueca que habilita servicios NFC contactless (pagos, transporte, control de acceso) en wearables.

- Funciona como **GlobalPlatform as a Service** para JavaCards
- Permite gestionar applets en dominios de seguridad en la nube
- Se usa como intermediario entre fabricantes de dispositivos y partners financieros
- Se puede escribir NDEF URLs al wearable via la app FIDESMO

> [!danger] FIDESMO y pagos en implantes
> Segun: "Puedes tener EMV, o puedes tener implantes, pero no puedes tener ambos." Visa y Mastercard no permiten EMV en implantes humanos. FIDESMO no permitira aplicaciones de pago en implantes.

### Paycelet

- Brazalete de pago de empresa alemana
- Usa chip con DESFire EV1 + Mifare Classic (SAK28)
- Se enlaza con Curve para pagos internacionales
- El chip es probablemente una JavaCard con applets EMV, DESFire y Mifare corriendo simultaneamente

### Estructura de un wearable de pago

| Componente | Descripcion |
|-----------|-------------|
| JavaCard | Chip base |
| EMV Applet | Aplicacion de pago |
| DESFire Applet | Emulacion DESFire |
| Mifare Classic | Emulacion MFC (posible) |
| NDEF | Registros NDEF para URLs |

### Tokenizacion en wearables

- Virtual Ventra y HOP Fastpass: PAN estatico que es el mismo que el DPAN del dispositivo
- Apple Wallet HOP Fastpass usa SmartTap protocol
- El DPAN tiene validez de 5-10 anos

---

## 13. Terminales POS y Entornos de Testing

### Terminales de desarrollo gratuitos

| Proveedor | Descripcion | URL |
|-----------|-------------|-----|
| **Adyen** | Envia terminales de desarrollo y tarjetas de test gratis | https://www.adyen.com/signup |
| **Clover** | Terminales via Bug Bounty, conecta a procesamiento real de tarjetas | Clover Dev Program |
| **Stripe** | Lectores RFID para testing | stripe.com |
| **Payment Village** | Entorno de laboratorio en DEF CON | https://www.paymentvillage.org/ |
| **Mastercard Terminal Simulator** | Software de simulacion de terminal Mastercard | Via Payment Village |

### Adyen

- Los primeros 2 terminales son gratuitos
- Funcionan con entorno de test de Adyen
- Se pueden pedir mas sin factura (al menos un ano sin cobro)
- No disponible en todos los paises (ej: no Turquia)

### Clover

- Envian terminales fuera de US (confirmado: Rusia, UK)
- Conectan a procesamiento real de tarjetas
- Miura m010 (usado por myshopify/paypal) tiene R#CE que da acceso a internals

### Otros lectores

- Lectores SumUp tienen mecanismo antimanipulacion que los inutiliza al abrirse
- Los terminales antiguos (pre-contactless) pueden servir para testing
- Verifone se puede comprar online (~20 EUR) con cable USB

> [!info] Antimanipulacion de terminales
> En la comunidad se ha observado que, habitualmente, el codigo y los datos dentro de un terminal POS se almacenan en RAM, y los mecanismos antimanipulacion (tampers) simplemente cortan la alimentacion, borrando la RAM al detectar la apertura.
>
> **Estado:** observado en comunidad.

---

## 14. Biometria en tarjetas EMV

### Tarjetas biometricas (huella dactilar)

- **Thales** fue seleccionado por Bank of Cyprus para suministrar la primera tarjeta EMV biometrica de doble interfaz del mundo
- Usa reconocimiento de huella dactilar en vez de PIN
- Compatible con terminales existentes
- Funciona tanto en modo contacto como contactless

### Proceso de enrollment

1. Se realiza en la sucursal bancaria bajo supervision
2. Se inserta la tarjeta en un lector especial
3. El lector solicita a la tarjeta iniciar el modo enrollment
4. El usuario presiona su dedo en el sensor de la tarjeta
5. Solo 4 muestras de 1 dedo
6. **No es reprogramable** por el usuario (requiere canal seguro con TSM del banco)

### Limitaciones

- El enrollment via app movil seria posible en Android pero complicado
- En iOS, las limitaciones del API NFC hacen dificil mantener la tarjeta energizada mientras se pulsa el dedo
- Timeout de ~30 segundos para comunicacion NFC en iOS
- UX problematica: mantener la tarjeta en el dorso del telefono y pulsar el dedo

---

## 15. ATS/ATR en el contexto Contactless

| Concepto | Interfaz | Descripcion |
|----------|----------|-------------|
| **ATR** | Contact (pines) | Answer To Reset - respuesta al reset del chip |
| **ATS** | Contactless (NFC) | Answer To Select - equivalente al ATR en NFC |

> [!info] Equivalencia
> En tarjetas RFID **no existe ATR**. El equivalente es **ATS** (Answer To Select). Para obtener informacion similar a `sc info` en una tarjeta sin contacto, se usa `hf 14a info` que devuelve UID, ATQA, SAK, ATS.

---

## 16. Tokenizacion y DPAN

### Conceptos

| Termino | Significado |
|---------|-------------|
| **FPAN** | Funding PAN - Numero de tarjeta fisica original |
| **DPAN** | Device PAN - Token/numero virtual del dispositivo |
| **Deanonimizacion** | Proceso de vincular DPAN con FPAN |
| **TSP** | Token Service Provider - Gestiona la tokenizacion |

### Datos clave

- El DPAN tiene validez de **5-10 anos** desde su generacion
- Es **estatico** para cada par dispositivo+tarjeta (no cambia por transaccion)
- Se puede ver dentro de la app del wallet (ultimos 4 digitos)
- Cambiar de dispositivo genera un nuevo DPAN
- Las redes de pago ofrecen servicios de deanonimizacion a comercios

### Deanonimizacion y privacidad

- TFL (Transport for London) puede mostrar todas las transacciones hechas con tokens moviles si se da el numero de tarjeta original
- MTA (New York) solo requiere el PAN para deanonimizar - no requiere CVV ni expiracion
- No hay forma de excluirse de la deanonimizacion
- Esto crea riesgo de abuso por parte de las empresas con acceso

### Anti-tracking

Lo que los wallets SI hacen para privacidad:
- Eliminar nombre del titular de la informacion de tarjeta
- CVV dinámico en modo de compatibilidad magstripe
- Numero de tarjeta diferente (DPAN) al original

---

## 17. Herramientas y Recursos Externos

### Herramientas de software

| Herramienta | Desarrollador | Descripcion | URL |
|------------|--------------|-------------|-----|
| EMV Card Simulator | mrautio | Simulador de tarjeta EMV (requiere GlobalPlatform) | https://github.com/mrautio/emv-card-simulator |
| EMVemulator | MatusKysel | Emulador EMV (ataque downgrade, MasterCard, ~66 intentos) | https://github.com/MatusKysel/EMVemulator |
| EMV-CAP | doegox | Emulacion Python de dispositivo EMV-CAP | https://github.com/doegox/EMV-CAP |
| SwipeYours | dimalinux | Herramienta de swipe EMV | https://github.com/dimalinux/SwipeYours |
| NFCGate | nfcgate | Framework relay NFC Android | https://github.com/nfcgate/nfcgate |
| NFCProxy | relays | APKs para Card/Terminal emulator | https://gitlab.com/relays/nfcproxy |
| EMV-NFC-Paycard-Enrollment | devnied | Libreria Android para lectura de tarjetas EMV | https://github.com/devnied/EMV-NFC-Paycard-Enrollment |
| Bank Card Reader | devnied | App Android que lee datos de tarjeta NFC | Google Play: `com.github.devnied.emvnfccard` |
| Credit Card Reader Pro | | App Android para emular terminal | Google Play |
| RFIDIOt | AdamLaurie | Libreria Python para RFID (incluye pn532emulate) | https://github.com/AdamLaurie/RFIDIOt |
| Cardpeek | | Software para leer y analizar tarjetas inteligentes | |

> [!warning] Amenaza analizada (no es una herramienta recomendada)
> En el ecosistema circulan kits comerciales clandestinos (p. ej. el conocido como "Z-NFC") orientados a **fraude de pago por relay NFC**. Se mencionan unicamente como amenaza a tener en cuenta en el modelo de riesgo; no se enlaza ni se documenta su uso. Las contramedidas relevantes son las descritas en §7 (Relay Protection / RTT, CDA, verificacion de UID/ATS).

### Recursos web

| Recurso | Descripcion | URL |
|---------|-------------|-----|
| EMV Lab TLV Utils | Parser/decoder de TLV EMV | https://emvlab.org/tlvutils |
| EFTLab EMV Issuer Test Keys | Claves de test EMV | https://www.eftlab.co.uk/knowledge-base/404-emv-issuer-test-keys/ |
| EFTLab CA Public Keys | Lista de claves publicas CA | https://www.eftlab.co.uk/knowledge-base/243-ca-public-keys/ |
| Payment Village | Comunidad de investigacion de pagos | https://www.paymentvillage.org/ |
| EMV Race | Retos EMV | https://emvrace.github.io/ |
| Practical EMV Relay Protection | Paper sobre relay Apple Pay/Visa | https://practical_emv.gitlab.io/ |
| ARQC Calculator | Calculadora de criptogramas CVN10 | https://paymentcardtools.com/arqc-calculators/cvn10 |
| EMV-CAP UCLouvain | Emulacion de dispositivo EMV-CAP | https://sites.uclouvain.be/EMV-CAP/Application/ |
| NFC Overview (Analog Devices) | Introduccion tecnica a NFC | https://www.analog.com/en/resources/app-notes/secure-microcontrollers-nfc-overview.html |

### Presentaciones y videos

| Titulo | Autor/Evento | URL |
|--------|-------------|-----|
| Making Sense of EMV Card Data | Steven Murdoch (DEF CON Payment Village) | https://www.youtube.com/watch?v=uOR508ZN2qY |
| Salvador Mendoza DEF CON 29 | Salvador Mendoza | https://www.youtube.com/watch?v=VOIvEqjJNOY |
| Rip and Tear - EMV | quentyn/| https://www.youtube.com/watch?v=M0LBpFA0OuE |
| Clone Google Pay/MasterCard | quentyn | https://www.youtube.com/watch?v=RwU3AnNAjPc |
| Unveiling Online Banking Auth Devices | doegox | https://speakerdeck.com/doegox/unveiling-online-banking-authentication-devices |
| Hand in Your Pocket (BH EU 21) | | https://www.blackhat.com/eu-21/briefings/schedule/ |
| New Vulnerabilities in Public Transport | TY (Payment Village) | https://www.paymentvillage.org/resources |
| Porting Doom to Payment Terminal | th0mas | https://th0mas.nl/2022/07/18/porting-doom-to-a-payment-terminal/ |
| Reversing NFC Smart Cards | | https://qabs.cz/prednasky/Reverzovani_NFC_smartkaret.pdf |
| Smartcard Security | hack.lu 2008 | http://archive.hack.lu/2008/smartcard-security_hacklu2008.pdf |
| EMV Practical Thesis | TalTech | https://digikogu.taltech.ee/et/Download/e2c17921-463e-4f98-a3fe-ed7d3506d890 |
| Plastic Money History | computer.rip | https://computer.rip/2023-09-03-plastic-money.html |

### Libros

- **Libro de Salvador Mendoza** sobre RFID/NFC (en espanol) - se sugiere comprar la traduccion al ingles

### Fuzzing EMV

- En la comunidad se desarrollo un fuzzer de lectores RFID usando Proxmark3 para EMV y Mifare Classic

---

## 18. Investigadores y Referencias Academicas

### Investigadores destacados

| Investigador | Area | Contribuciones |
|-------------|------|----------------|
| **Salvador Mendoza** (@Netxing / @salmg) | Relay attacks, EMV standalone modes | hf_msdsal, hf_reblay, PINATA |
| **merlok** | EMV client commands, PM3 development | Comandos EMV en cliente PM3 |
| **doegox** | EMV-CAP, bank auth devices | EMV-CAP Python, presentaciones |
| **TY (Timur Yunusov)** | Mobile wallet vulnerabilities | Cryptogram Confusion, transit attacks |
| **kormax** | Mobile payments, ATS analysis | Analisis de emulacion ATS, relay |
| **Steven Murdoch** | EMV data analysis | Making Sense of EMV Card Data |
| **Ross Anderson's team** (Cambridge) | EMV security | Investigacion fundamental EMV |
| **Eric Poll's team** | EMV security | Investigacion EMV |
| **L_AGalloway** | EMV security | |
| Comunidad (autor anonimo) | Relay, ECP support | py3_reblay_send_apdu, traces ECP (contribucion de comunidad) |
| **rfidiot (Adam Laurie)** | RFID/EMV MITM | Aperture Labs MITM device, RFIDIOt |
| **Samy Kamkar** | Magspoof, magstripe | Desactivar bit chip&pin |

### Papers academicos clave

- **Practical EMV Relay Protection**: https://practical_emv.gitlab.io/assets/practical_emv_rp.pdf
- **PINATA - PIN Automatic Try Attack**: DEF CON 29 (Salvador Mendoza)
- **Cryptogram Confusion** (TY): Vulnerabilidad en Apple Pay, Samsung Pay, GPay
- **New Vulnerabilities in Public Transport Schemes** (TY)
- **More is Less: Extra Features in Contactless Payments Break Security** (referencia academica)

---

## 19. Troubleshooting EMV en Proxmark3

### Problema: "Field currently inactive, cannot send an APDU"

| Aspecto | Detalle |
|---------|---------|
| **Problema** | Los comandos `emv gpo` o `emv readrec` retornan este error aunque `hf 14a info` detecte la tarjeta |
| **Causa** | En \x00FW\x00 reciente, el campo RF no se mantiene activo entre comandos EMV. El flag `-k` no persiste. La tarjeta se apaga antes de enviar el APDU |
| **Solucion** | Usar `hf 14a apdu -sk` para activar y mantener el campo manualmente, luego ejecutar comandos EMV |

```bash
# Workaround completo:
hf 14a apdu -sk -d 00A404000E325041592E5359532E444446303100 # SELECT PPSE
# Despues de esto, los comandos emv funcionan
emv readrec -kt 0101
```

### Problema: `emv search` no muestra resultados / "No card in field"

| Aspecto | Detalle |
|---------|---------|
| **Problema** | `emv search` retorna "No card in field" o "APDU: No APDU response" |
| **Causa** | La tarjeta puede ser ISO 14443-B, no 14443-A. O el campo HF esta apagado |
| **Solucion** | Verificar tipo con `hf 14b reader`. Usar `emv search -st` para forzar seleccion y GPO. Asegurarse que el campo HF esta activo |

### Problema: Errores de compilacion de hf_reblay

| Aspecto | Detalle |
|---------|---------|
| **Problema** | Errores `RESP_INDEX_ATQA undeclared`, `RESP_INDEX_UIDC1 undeclared`, etc. |
| **Causa** | Compilar contra el fork personal de Salvador en vez del repo oficial RRG |
| **Solucion** | Usar el repositorio oficial `rfidresearchgroup/proxmark3` y agregar solo el archivo standalone |

```bash
# Correcto:
git clone https://github.com/RfidResearchGroup/proxmark3.git
# Agregar hf_reblay.c a armsrc/Standalone/
make clean && make all
```

### Problema: No se puede leer tarjeta EMV / no detecta

| Aspecto | Detalle |
|---------|---------|
| **Problema** | La tarjeta no se detecta o no se puede leer |
| **Causa** | Distancia incorrecta entre tarjeta y antena PM3. Colision con otras tarjetas/tecnologias en la misma tarjeta |
| **Solucion** | Apilar la tarjeta sobre otras sin chip/antena para dar la distancia correcta (~1-2 cm). Usar bloque de post-it como espaciador |

### Problema: Emulacion en POS no funciona (hf_reblay)

| Aspecto | Detalle |
|---------|---------|
| **Problema** | La emulacion contra POS real no completa la transaccion |
| **Causa** | El PM3 recibe la respuesta de la tarjeta pero en formato incorrecto. Bluetooth delay excesivo |
| **Solucion** | Asegurar que los datos se envian como byte list al PM3. Usar el script Python de referencia. Reducir distancia Bluetooth. Mantener la tarjeta en el telefono durante toda la operacion |

### Problema: Cardholder Name vacio

| Aspecto | Detalle |
|---------|---------|
| **Problema** | `emv reader` muestra `Cardholder Name...... /` vacio |
| **Causa** | El emisor de la tarjeta decide que datos expone sobre cada interfaz. El nombre del titular es opcional |
| **Solucion** | No hay solucion - es decision del emisor. Tarjetas instantaneas (prepaid/debit) pueden no tener nombre programado |

### Problema: "emv scan" no funciona

| Aspecto | Detalle |
|---------|---------|
| **Problema** | El comando `emv scan` retorna error o no hace nada |
| **Causa** | Faltan argumentos requeridos |
| **Solucion** | Ver `emv -h` para sintaxis correcta. Usar `emv scan -satc` para escaneo completo con generacion de JSON |

### Problema: No puedo salir del modo continuo (-@)

| Aspecto | Detalle |
|---------|---------|
| **Problema** | `emv exec` en modo continuo no responde a Ctrl+C o Enter |
| **Causa** | Bug de UI |
| **Solucion** | Mantener presionado el boton fisico del PM3 |

### Problema: Tarjeta bloqueada despues de muchas pruebas

| Aspecto | Detalle |
|---------|---------|
| **Problema** | La applet Mastercard en Google Pay responde "Protocol Error" y no funciona |
| **Causa** | El ATC (contador de transacciones) se desincronizo con el backend por exceso de pruebas EMV |
| **Solucion** | Eliminar y volver a agregar la tarjeta en el wallet. No ejecutar `emv exec` demasiadas veces en tarjetas activas |

### Problema: Tag collision con MFC en tarjeta EMV

| Aspecto | Detalle |
|---------|---------|
| **Problema** | `hf mf autopwn` o `hf mf chk` fallan por colision con la tecnologia Smart MX / EMV |
| **Causa** | La tarjeta tiene multiples tecnologias (EMV + MFC) que colisionan |
| **Solucion** | Apilar tarjeta sobre otras sin chip para dar distancia correcta. El MFC expuesto suele tener claves FF por defecto y estar en blanco |

### Problema: hf 14a no detecta tarjetas de credito

| Aspecto | Detalle |
|---------|---------|
| **Problema** | `hf 14a reader` no detecta ninguna tarjeta de credito con tap |
| **Causa** | Problema de hardware - antena HF danada o mal conectada |
| **Solucion** | Verificar conexion de antena para diagnostico de hardware |

---

## Crosslinks

- [[MIFARE]] - Tecnologia MIFARE subyacente en algunas tarjetas
- [[DESFire]] - DESFire EV1/EV2 en wearables de pago
- [[ISO 7816 - Smartcards]] - Estandar de smartcard contacto
- [[NFC General]] - Fundamentos NFC
- [[ePassport]] - Otro uso de tecnologia contactless segura
- [[Control de acceso fisico (PACS)]] - Control de acceso con tarjetas
- [[Ultralight NTAG]] - Posible componente en sistemas de transporte
- [[ISO 15693]] - Estándar NFC de mayor alcance

---