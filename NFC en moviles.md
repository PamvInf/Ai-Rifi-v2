---
title: "NFC en moviles"
aliases:
  - "#mobile-nfc"
  - "Mobile NFC Channel"
  - "Android NFC"
  - "iOS NFC"
  - "Apple Wallet NFC"
  - "Google Wallet NFC"
  - "HCE Mobile"
  - "Card Emulation Mobile"
tags:
  - mobile
  - NFC
  - Android
  - iOS
  - HCE
  - wallet
  - ECP
  - Aliro
  - HomeKey
  - CarKey
  - VAS
  - SmartTap
  - DESFire
  - Seos
  - Mifare
date: 2026-06-08
---

# NFC en moviles

> [!warning] Uso responsable
> Esta nota documenta investigación de seguridad, análisis técnico y modelos de amenaza sobre sistemas RFID/NFC/PACS. Úsala solo en laboratorio, hardware propio o entornos con autorización explícita. No debe aplicarse sobre sistemas ajenos, activos o en producción.

---

## Tabla de Contenidos

- [[#1. Apple Enhanced Contactless Polling (ECP)]]
- [[#2. Apple VAS (Value Added Services)]]
- [[#3. Apple Home Key]]
- [[#4. Car Key / Digital Car Key (DCK)]]
- [[#5. Aliro -- Estándar de Acceso Universal]]
- [[#6. GymKit y BLE over NFC]]
- [[#7. NameDrop y AirDrop via NFC]]
- [[#8. Tarjetas de Transito en Wallet]]
- [[#9. Google Wallet y Android NFC]]
- [[#10. iOS HCE API (Host Card Emulation)]]
- [[#11. Identidad Digital (mDL / ISO 18013)]]
- [[#12. Secure Element Internals]]
- [[#13. Deteccion de Dispositivos Moviles]]
- [[#14. HID Seos y Mobile Access]]
- [[#15. Programacion NFC en iOS (CoreNFC)]]
- [[#16. Programacion NFC en Android (HCE)]]
- [[#17. Samsung Wallet y FeliCa]]
- [[#18. Multi-Purpose Tap (MPT)]]
- [[#19. Proxmark3 y Dispositivos Moviles]]
- [[#20. Hardware Lectores Compatible con ECP]]
- [[#21. Tarjetas Chinas T-Union como Access Card]]
- [[#22. Troubleshooting]]
- [[#23. Referencias y Recursos]]

---

## 1. Apple Enhanced Contactless Polling (ECP)

ECP es un mecanismo propietario de Apple que permite a un lector NFC enviar un frame especial durante el polling loop. El dispositivo Apple analiza este frame y decide si activar una tarjeta especifica en modo express (sin autenticacion).

### 1.1 Estructura del Frame ECP

| Campo | Valor | Descripcion |
|-------|-------|-------------|
| Header | `0x6A` | Byte fijo de inicio ECP |
| Version | `0x01` / `0x02` | ECP v1 (loyalty) o v2 (express mode) |
| Terminal Info | (compuesto) | flags + tipo + subtipo + longitud payload |
| Payload | variable | Datos especificos del caso de uso |

### 1.2 Frames ECP Conocidos

| Comando / Frame | Uso | Tipo |
|-----------------|-----|------|
| `6a02c30209010001` | Car Key pairing (BMW) | ECPv2 |
| `6a01c30000` | GymKit activation | ECPv1 |
| `6a02c3020002ffff` | Hyatt access card wakeup | ECPv2 |
| ECPv2 TRANSIT `03095A` | Navigo express mode (Paris) | ECPv2 Transit |

> [!tip] Verificacion rapida de ECP
> Para verificar que ECP funciona, envia el frame de Car Key (`6a02c30209010001`). Si el iPhone muestra un popup de BMW, ECP esta funcionando correctamente.

### 1.3 Comandos Proxmark3 para ECP

```
hf 14a raw -akc 6a01c30000
```
Envia frame ECP GymKit (repetir 3 veces).

```
hf 14a config --pla ecp.identity
```
Configura Polling Loop Annotation para mDOC/identity.

```
hf 14a raw -akc 6a02c30209010001
```
Envia frame ECP Car Key.

```
nfc type4a read -v
```
Lee NDEF Type 4A despues de activar ECP.

### 1.4 Implementacion con PN532

kormax publico un repositorio con ejemplo de ECP usando PN532 + nfcpy:

- Repo: `https://github.com/kormax/apple-enhanced-contactless-polling`
- Ejemplo de uso con nfcpy en Python:

```python
target = clf.sense(
    RemoteTarget("106A"),
    broadcast=ECP.home(identifier=repository.get_reader_group_identifier()).pack(),
)
```

> [!warning] Timeout en PN532
> Si el script falla con timeout, aumentar el timeout de `in_communicate_thru` de `0.1` a `0.25` o `0.3`. Tambien puede ser necesario setear `change_baudrate = False` en `nfc/clf/pn532.py` linea 390 para adaptadores UART chinos defectuosos.

### 1.5 ECPv1 vs ECPv2

| Caracteristica | ECPv1 | ECPv2 |
|---------------|-------|-------|
| Uso | Loyalty passes | Express mode (transit, access, car key) |
| Formato | Estatico, no configurable | Configurable por caso de uso |
| Disponibilidad lectores | Mas comun | Mas restringido, requiere firmware especial |

### 1.6 Comportamiento iOS 17+ con Polling

iOS 17 introdujo un cambio: si el telefono detecta polling completo NFC-A/B/F/V, **no** abre Wallet. Solo reacciona a frames que parecen de terminal de pago (sin Type V polling). Esto previene que telefonos Android cercanos activen Wallet por accidente.

---

## 2. Apple VAS (Value Added Services)

VAS es el protocolo de Apple para leer passes (loyalty, tickets) desde el Wallet de forma inalambrica.

### 2.1 Funcionamiento

1. El lector envia un frame ECP VAS
2. El dispositivo responde si tiene un pass compatible
3. El lector selecciona el pass via `hf 14a reader`
4. Se intercambian datos cifrados (ECDH + KDF -> AES GCM/CCM)

### 2.2 Comandos Proxmark3 para VAS

```
hf vas reader --pid pass.com.passkit.pksamples.nfcdemo -f /path/to/privkey.der -@
```

| Parametro | Descripcion |
|-----------|-------------|
| `--pid` | Pass Type Identifier del pass |
| `-f` | Path a la clave privada DER |
| `-@` | Modo debug/verbose |

### 2.3 Modos VAS

| Modo | Comportamiento |
|------|---------------|
| VAS only | Solo lee passes VAS |
| VAS and Payment | Puede leer multiples passes + tarjeta de pago en un solo tap |
| VAS or Payment | Lee uno u otro |

> [!info] VAS y Payment Mode
> Con "VAS and Payment", el lector puede leer multiples passes con diferentes pass type IDs. Solo el primer pass aparece en tooltip. Si se setea VAS pero luego se lee pago, la UI se comporta de forma erratica.

### 2.4 Certificados VAS

- Se requiere un certificado VAS emitido por Apple (dificil de obtener para individuos).
- El proyecto `apple-vas` de kormax documenta el protocolo completo: `https://github.com/kormax/apple-vas`
- La clave privada del pass esta dentro del `.pkpass` como texto plano.

---

## 3. Apple Home Key

Home Key es el protocolo NFC para desbloquear cerraduras HomeKit usando iPhone/Apple Watch.

### 3.1 Arquitectura

- Basado en el protocolo Car Key (CCC Digital Key)
- Usa criptografia asimetrica (EC P-256)
- Funciona en modo express (sin autenticacion)
- Las credenciales se generan localmente en el dispositivo, sin servidores Apple

### 3.2 Comandos y Proceso

**Reader Group Identifier** (8 bytes, broadcast en ECP):

```python
def get_reader_group_identifier(self):
    return (hashlib.sha256("key-identifier".encode() + self.get_reader_private_key())).digest()[:8]
```

**Frame ECP para Home Key:**

```python
ECP_HEADER = 0x6A

class ECPV2(ECP):
    @staticmethod
    def home(identifier: bytes, **kwargs):
        return ECPV2(
            terminal_type=0x02,
            terminal_subtype=0x06,
            payload=(
                [0x02, 0x11, 0x00],  # HomeKey identifier
                identifier            # 8 bytes reader group ID
            ),
            **kwargs
        )
```

### 3.3 Implementacion de Lector Home Key

- Repo completo: `https://github.com/kormax/apple-home-key-reader`
- Implementacion ESP32: `https://github.com/rednblkx/HomeKey-ESP32`
- El analisis del protocolo (kormax) describe donde residen los materiales de clave del reader dentro del provisioning HAP. Sobre una cerradura propia, la reader private key se ubica en el provisioning local (`HomeDomain/Library/Passes/Cards`). Esto es analisis del esquema, no una via para atacar instalaciones ajenas.

### 3.4 Troubleshooting Home Key

| Problema | Solucion |
|----------|----------|
| Pass no aparece en pantalla tras ECP | ECP solo activa anticollision; se necesitan mas comandos del protocolo Home Key para que la UI muestre el pass |
| Verificar si ECP activa Home Key | Desactivar express mode para esa key; si aparece pantalla de autenticacion, ECP funciona |
| No se encuentran pkpass en backup | Buscar en `HomeDomain/Library/Passes/Cards` (no solo `Passes`). Los passes de tarjeta no se ven como carpetas normales |
| Private key no correcta | La private key debe tener longitud par en hex. Las device keys empiezan con `02`/`03` (compressed) y son impares |

> [!tip] Verificacion rapida de Home Key
> Para verificar que el ECP esta activando la credencial correcta, desactiva express mode. Si la tarjeta aparece pidiendo autenticacion biometrica, el ECP esta funcionando.

### 3.5 Estructura de Keys

| Tipo | Longitud | Prefijo | Descripcion |
|------|----------|---------|-------------|
| Reader private key | Par bytes | variable | Inyectada en el lock via HAP |
| Device/Endpoint public key | Impar bytes | `02`/`03` | Clave publica del dispositivo |
| Reader Group ID | 8 bytes | - | SHA256("key-identifier" + reader_privkey)[:8] |

### 3.6 HAP y Provisioning

Los datos del reader se extraen via HAP (HomeKit Accessory Protocol):
- Reader setup request contiene private key en TLV tag `02`
- Apple usa codificacion TLV8 (type y length siempre 1 byte)
- El pass de tarjeta de credito extraido del backup, si se comparte, aparece como "remotamente desactivado" en el dispositivo del receptor

---

## 4. Car Key / Digital Car Key (DCK)

### 4.1 Descripcion

DCK permite usar el telefono como llave del coche via NFC. Basado en el estandar CCC (Car Connectivity Consortium).

- Se activa con frame ECP `6a02c30209010001` (BMW)
- Usa SPAKE2+ para pairing
- El fabricante del vehiculo debe proveer certificados raiz validos
- Proxmark3 fue usado en Veritasium para demostrar exploit de Express Transit Visa

### 4.2 Implementacion de Lector

- El lector necesita certificados del fabricante (no se pueden auto-firmar)
- El proceso de enrollment falla si el certificado raiz no es confiable para el OEM
- Skoda (VW Group) 2025+ implementa ECP en sus lectores NFC con identificador de marca `FFF` (sin asignar), lo que sugiere uso principal para evitar que Apple Wallet se abra al acercar el telefono

### 4.3 Video Demostracion

- Veritasium uso Proxmark3 para demo Apple Pay Express Transit Visa exploit
- `https://youtu.be/YSJY3DvnybE`

---

## 5. Aliro -- Estándar de Acceso Universal

### 5.1 Descripcion General

Aliro es un estándar NFC/BLE/UWB para control de acceso digital, desarrollado por Apple, Samsung, Google, NXP, Assa Abloy, y otros bajo la CSA (Connectivity Standards Alliance).

| Caracteristica | Detalle |
|---------------|---------|
| Transportes | NFC, BLE, BLE+UWB |
| Criptografia | Asimetrica (ECDSA), basado en Car/Home Key |
| Provisioning | Matter-based (Home) o API comercial (Enterprise) |
| Version actual | Pre-release 0.9 (en Apple y Google Wallet) |
| AID iOS | `A000000909ACCE5501` / `A000000909ACCE5502` ("CopernicusAliro") |

### 5.2 Aliro en Wallets

| Wallet | Estado | Notas |
|--------|--------|-------|
| Apple Wallet | Soportado (via Matter locks) | Genera credenciales automaticamente al agregar cerradura Matter |
| Samsung Wallet | Soportado (via Matter locks) | Similar a Apple |
| Google Wallet | Parcial | Kastle Systems primer proveedor comercial. No soporta Matter locks aun |

### 5.3 Provisioning de Credenciales

**Via Matter (Home/DIY):**
1. Emular un lock Matter con atributos Aliro
2. El hub del smart home (Apple Home, SmartThings) genera credenciales
3. Las credenciales aparecen automaticamente en la Wallet del usuario

**Via API Comercial:**
1. Acuerdo comercial con el OEM de Wallet
2. Se obtiene acceso a API de provisioning
3. Costo estimado: $1.5-5/usuario/anio

> [!info] Precios Aliro
> Apple cobra ~$3-5/usuario/anio por "Apple Access Platform". NXP cobra ~$2/usuario/anio por licencia Mifare. Aliro probablemente elimina el royalty de tecnologia, dejando solo la tarifa del wallet provider. Kastle Systems afirma ser "3x mas barato" que alternativas.

### 5.4 Estructura Criptografica Aliro

| Campo | Tamano | Descripcion |
|-------|--------|-------------|
| Verification Key | 65 bytes | Clave publica EC (inyectada en reader) |
| Signing Key | 32 bytes | Clave privada EC (inyectada en reader) |
| Group Identifier | 16 bytes | Identifica la instalacion |
| Group Sub-Identifier | 16 bytes | Sub-grupo |
| Group Resolving Key | 16 bytes | IRK de Bluetooth |

### 5.5 Flujo de Autenticacion Aliro (Teorico)

1. Reader solicita auth con random transaction ID + readerGroupId
2. Device genera ephemeral keypair, responde con firma usando VerificationKey
3. Reader verifica firma, genera su propio ephemeral keypair, envia con firma usando SigningKey
4. Se establece clave AES via ECDSA + HKDF
5. Device genera firma con CredentialKey para probar identidad
6. Reader busca public key del endpoint via endpointId y verifica

### 5.6 Aliro y ESPHome

JohnMcLear trabajo en soporte Aliro para ESPHome con lectores ST25R300, PN7160, PN532:
- Se necesita soporte polling loop annotations
- Para chips RAW: annotation frame se envia despues de WUPA
- Para NCI: solo PN7161 soporta via NCI tag propietario

### 5.7 Aliro 1.0 Specification

- Publicada por CSA: `https://csa-iot.org/newsroom/introducing-aliro-1-0-a-unified-standard-to-transform-the-access-control-ecosystem/`
- Incluida en PM3 client (PR de kormax)

---

## 6. GymKit y BLE over NFC

### 6.1 Activacion

Frame ECP GymKit: `6a01c30000`

```
hf 14a raw -akc 6a01c30000
```
Repetir 3 veces. Luego leer con `nfc type4a read -v`.

### 6.2 Respuesta del Dispositivo

El Apple Watch responde con:
- UID: `00 01 02 03`
- NDEF Type 4 tag conteniendo BLE OOB pairing data
- MIME type: `application/vnd.bluetooth.secure.le.oob`

### 6.3 Estructura BLE OOB

```
BLEEIRContainer(
  ROLE: 01
  LE_SC_RANDOM: c4a5180bf523c0ae5edf6740a697c0ba
  LE_SC_CONFIRM: fe745463b20297cc1f94e63725ced932
  LOCAL_NAME_FULL: e6b4dd25c52c5cbf
  MAC_ADDRESS: b39dcb7be95001
)
```

> [!warning] Limitacion del parser PM3
> El parser NDEF integrado confunde este registro BLE OOB como BR/EDR OOB porque solo verifica `"application/vnd.bluetooth"` sin distinguir `"application/vnd.bluetooth.secure.le.oob"`. Usar `-v` para ver datos completos.

### 6.4 Obstaculos

- Pairing requiere BLE usando datos del NDEF
- Posible necesidad de autenticacion MFi via chip especial
- kormax no logro completar la conexion BLE

---

## 7. NameDrop y AirDrop via NFC

### 7.1 NameDrop

NameDrop usa NFC para intercambiar BLE MACs entre iPhones:
1. Un iPhone envia ECP como poller con su BLE MAC (6 bytes)
2. El otro iPhone detecta el frame, espera a que el primero entre en fase listener
3. El segundo iPhone envia su propio ECP al primero
4. Se intercambian BLE MACs para iniciar comunicacion

### 7.2 AirDrop via NFC

En una segunda iteracion:
1. Uno de los dispositivos zeroa su MAC en el ECP
2. El otro dispositivo entra en modo handover, se hace seleccionable con UID `00010203`
3. Se selecciona AID `A000000858044F53452E4348`
4. Se intercambia payload CBOR con MIME `com.apple.boop.SNAP`
5. El payload contiene claves EC, firmas, y datos de identidad

### 7.3 Payload CBOR Decodificado

```json
{
    0: '1.0',
    1: 'com.apple.boop.SNAP',
    2: [
        {
            0: 'Bonjour',
            'port': 80,
            'ipAddress': "deadbeefdeadbeef..."
        }
    ],
    3: {
        0: "4e696969",
        1: "REDACTED 91 bytes (ASN1 Certificate)",
        2: "REDACTED 16 bytes",
        3: "deadbeef6969",
        4: "REDACTED 64 bytes"
    }
}
```

---

## 8. Tarjetas de Transito en Wallet

### 8.1 Apple Wallet -- Tarjetas Soportadas

| Tarjeta | Tecnologia | AID | Notas |
|---------|-----------|-----|-------|
| Navigo (Paris) | Calypso | `A0000004040125(0901010001)` | ECP2 TRANSIT, TCI `03095A`. Random UID. Accesible via NFC-A y NFC-B |
| T-Money (Korea) | KS X 6924 (NFC-B) | - | Codename "Nightfury". Se puede agregar desde demo de la app "My T-Money" sin KYC coreano |
| Octopus (HK) | FeliCa + SE | - | En Google Wallet via SE. Dos soluciones: HCE tunneling (cualquier Android) y SE+NFC-F (dispositivos certificados) |
| Presto (Toronto) | DESFire | Mifare2GO `A00000039656434103F2142000000000` | HCE solo, dynamic UID |
| Orca (Seattle) | DESFire | `A00000039656434103F213F213F000000000` | Primer "transfer card balance" de fisica a digital |
| Suica (Japan) | FeliCa | - | En Samsung Wallet para dispositivos post-2027 |
| Charlie Card (Boston) | EMV/MFDES | - | Migrando de MFC local-balance a account-based |
| MARTA (Atlanta) | DESFire | `F21450`, DFNAME `A00000039656434103F2145000000000` | En Google y Apple Wallet |
| City 17 (Sofia) | DESFire | `F121A0`, DFNAME `A00000039656434103F121A000000002` | Account-based, compatible con Observe Mode |
| Opus (Quebec) | Calypso | `A000000291D1240400` | Decoder "Maple" en iOS 26.4+ |
| La Carte (Nice) | Calypso | `A0000004040125090101` | Decoder "Springwater" en iOS 26.6 |
| iPass (Taiwan) | MFC | - | Proximamente en Google Wallet via SE |
| Kartu Multi Trip (Jakarta) | FeliCa | - | En Samsung Wallet |
| TOICA / ICOCA (Japan) | FeliCa | - | Proximamente en Osaifu-Keitai y Google Wallet |

### 8.2 Google Wallet -- Tarjetas con Secure Element

Dispositivos soportados:
- Todos los Google Pixel (Android 12+)
- Samsung flagship ultimos 2 anios
- Xiaomi 2023+
- Todos con "Android SE Ready Alliance" certified SE

### 8.3 Comportamiento de Transito Express

| Plataforma | Comportamiento |
|-----------|---------------|
| Apple Wallet | Express mode disponible si el operador implemento ECP en sus lectores |
| Google Wallet | "Observe Mode" detecta tipo de lector; express si el lector hace algo no-EMV (FeliCa, TypeV, ECP) |
| Samsung Wallet | Region-locked (CSC); excepto Navigo |

### 8.4 Obtener T-Union (China) sin tarjeta fisica

1. Descargar app AliPay
2. Registrar y verificar identidad (pasaporte biometrico via NFC scan)
3. Buscar "NFC" en la app, icono de telefono azul
4. Seleccionar tarjeta (verde, minimo 2 yuanes)
5. Pagar y seguir pasos hasta que aparezca UI de Apple Wallet

> [!warning] Verificacion de identidad necesaria
> Si la activacion falla, completar verificacion de identidad en: Cuenta -> Avatar -> My Namecard -> Verify identity. NFC scan del pasaporte biometrico es el metodo preferido.

### 8.5 T-Union Static UID

- UID es estatico solo en express mode
- Si se selecciona manualmente y autentica, el UID cambia
- El UID estatico se repite dentro de los historical bytes del ATS
- Esto permite usar el iPhone como tarjeta de acceso basada en UID

---

## 9. Google Wallet y Android NFC

### 9.1 Android 15 -- Nuevas APIs NFC

| API | Descripcion |
|-----|-------------|
| `registerPollingLoopFilterForService` | Permite a apps NFC especificar frames de polling custom para bypassar el wallet default |
| Observe Mode | El wallet analiza el lector antes de responder. Solo responde automaticamente si detecta lector no-EMV |
| `emulateNfcTechnologyATag` (privada) | Permite configurar ATQA/SAK/UID para emular tecnologias especificas |
| Reader mode configurable | Permite configurar polling loop custom cuando el dispositivo actua como lector |

### 9.2 Comportamiento Observe Mode (Google Wallet)

```
Reader polling -> Wallet analiza frames
  |
  +-- Solo NFC-A/B (parece EMV) -> Muestra overlay, requiere auth
  |
  +-- FeliCa / TypeV / ECP detectado -> Permite transaccion automaticamente
```

> [!info] Grace Period
> Despues de autenticar, hay un periodo de gracia de 3 minutos donde no se bloquean respuestas NFC.

### 9.3 Tarjetas "Observe Mode Incompatible"

Si tienes alguna de estas tarjetas, Observe Mode se desactiva automaticamente:
- CRTM (Madrid)
- ORCA (Seattle)
- Algunas WaveLynx DESFire access cards
- Algunas HID SEOS access cards

### 9.4 Deteccion de Dispositivo Movil (Android vs iOS)

| Caracteristica | Android HCE | Apple Wallet |
|---------------|-------------|-------------|
| ATQA | `0400` | `0304` |
| UID | Randomizado, empieza con `08` | Randomizado |
| Max baudrate | 106 kbps (limitado) | 106 kbps (limitado) |
| Comando `0xEE` | No responde | Responde OK (UX command) |
| PICC-level commands | No accesibles antes de AID select | Accesibles |
| Samsung powered off | UID fijo `11223344` NFC-B, `04...` NFC-A SAK 20 | UID random 4 bytes SAK 20 |

### 9.5 Emulacion de UID en Android

| Metodo | Requisito | Dispositivos |
|--------|-----------|-------------|
| Root + NFC Card Emulator Pro | Root | La mayoria, excepto algunos Samsung |
| Secure Element (OEM wallet) | Firmware chino | Xiaomi high-end, Huawei, Samsung (version china) |
| Polling Loop Filter (A15+) | App foreground/default | Pixels 8+, algunos flagships |

### 9.6 FeliCa en Android

- Radio FeliCa soportada en todos los chips NFC post-2012
- Osaifu-Keitai (emulacion via SE) es lo que falta fuera de Japon
- HCE-F disponible globalmente pero limitado:
  - System Codes solo en rango `4000-4FFF`
  - App debe estar en foreground
  - Root modules pueden remover limitaciones
- Pixel 11 podria habilitar Osaifu-Keitai globalmente (codenames `G4HCD`, `GM45K`, `GUJ0N`, `GZDQ6` detectados en Android 17 beta)

---

## 10. iOS HCE API (Host Card Emulation)

### 10.1 Disponibilidad

| Region | API | Limitaciones |
|--------|-----|-------------|
| EEA (EU) | `CardSession` / `NFCPaymentTagReaderSession` | Solo payments, requiere entitlement |
| Global | No disponible | - |

URLs de referencia:
- `https://developer.apple.com/support/hce-payment-transactions-in-payment-apps/`
- `https://developer.apple.com/documentation/corenfc/cardsession/`

### 10.2 Limitaciones Conocidas (HCE en iOS)

| Limitacion | Detalle |
|-----------|---------|
| No express mode | Siempre requiere autenticacion |
| No funciona en background | App debe estar abierta explicitamente |
| CoreNFC sheet feo | Se muestra un overlay del sistema feo durante la comunicacion |
| 15s timeout arbitrario | Limite de sesion NFC |
| WTX delay 1-2s | Primer SELECT APPLICATION recibe WTX en loop antes de llegar a la app |
| No AID auto-launch | No abre la app automaticamente al detectar un AID |
| Entitlement gratis | Se obtiene en ~1 dia sin certificaciones PCI/DAS (para access control) |

> [!warning] Review con HCE
> Primer review de app con HCE puede tardar 3 semanas. Reviewers de Apple no sabian que hacer con apps de access control via HCE. Recomendacion: poner "we don't do payments!!!" en notas para el reviewer.

### 10.3 Proceso de Obtencion del Entitlement

1. Llenar formulario en developer.apple.com
2. Al dia siguiente, entitlement concedido
3. Desarrollar app
4. Enviar a review (primer review puede tardar 3 semanas)
5. Subsequent reviews: duracion normal

---

## 11. Identidad Digital (mDL / ISO 18013)

### 11.1 Descripcion

Apple y Google Wallet soportan documentos de identidad digitales basados en ISO 18013 (mDL/mDOC).

### 11.2 Comandos Proxmark3 para mDOC

```
hf 14a config --pla ecp.identity
```

Luego usar NDEF T4 read para obtener handover request payload.

### 11.3 Flujo de Presentacion

| Paso | Descripcion |
|------|-------------|
| 1 | NFC negotiation (NDEF handover) |
| 2 | Device engagement via BLE o NFC |
| 3 | User approval (consent screen) |
| 4 | Transmision de claims cifrados via BLE |

### 11.4 Metodos de Transferencia

| Metodo | Apple | Google |
|--------|-------|--------|
| QR Code | Si | Si |
| NFC -> BLE | Si (solo este) | Si |
| NFC directa | No | Si |
| WiFi Direct | En iOS | Si |

### 11.5 Lectores y Verificacion

- Google Multipaz app: `https://github.com/openwallet-foundation/multipaz`
- Readers "super trusted" pueden skippear consent screen
- Apple recolecta audit logs cuando apps leen "payment cards" via NFC en iOS 26.6

---

## 12. Secure Element Internals

### 12.1 Modelos de SE en iOS

| Modelo | Dispositivos | Notas |
|--------|-------------|-------|
| P73 | <= iPhone XS | Sin applets "Key" |
| P73C10 | - | - |
| EOS | - | - |
| EOSB21 | - | - |

### 12.2 Tamano de Applets

| Applet | Codigo (install) | Instancia |
|--------|-----------------|-----------|
| SHUBAO / DAVENPORT / SEOS | 26,352 bytes | 1,293 bytes |
| MIFARE (Plus + DESFire) | 105,880 bytes | 6,107 bytes |
| COPERNICUS (Car/Home/Access Key) | 54,356 bytes | 5,900 bytes |
| SLALOM / FeliCa | 72,584 bytes | 3,973 bytes |
| NIGHTFURY (T-Money KS X) | 30,200 bytes | 6,820 bytes |

### 12.3 Memoria Total del SE

- Unos ~700KB disponibles para applets
- ~180KB usados por payment kernels (JCB+MC+Visa+Amex ~= 25% del SE)
- Cada key instance = 5,900 bytes = ~0.8%

### 12.4 SE en Android

| Chip | Dispositivos | Secure Memory |
|------|-------------|---------------|
| SN220 | Generic | 640KB ROM, 2MB flash, 80KB RAM |
| ST54J/K/L | Google Pixel 4+ | 4MB secure memory |
| Titan M2 | Pixel 6+ | KeyMaster/StrongBox |

### 12.5 RID (Registry Identifier)

| RID | Propietario |
|-----|-------------|
| `A000000704` | Apple (mayoria de applets propietarios) |
| `A000000396` | NXP (Mastercard, Interac, EFTPos, Mifare, PPSE) |

---

## 13. Deteccion de Dispositivos Moviles

### 13.1 Metodos para Detectar Emulacion

| Metodo | Descripcion |
|--------|-------------|
| Max baudrate | Moviles limitan a 106kbps; tarjetas fisicas soportan hasta 848kbps |
| ATQA | `0400` (Android HCE) vs `0304` (Apple Wallet) |
| UID prefix | Randomizado, empieza con `08` |
| Comando `0xEE` | Solo Apple Wallet responde OK |
| PICC commands | Google Wallet no responde antes de AID select |
| ATS historical bytes | T-Union repite UID dentro de historical bytes |
| DESFire GET_VERSION | Mobile Hyatt responde con info similar a Clipper |
| Read Signature | Retorna `0d` (not supported) en dispositivos moviles |

### 13.2 Samsung Galaxia S8/S9 Comportamiento NFC

| Estado | NFC-A UID | NFC-B UID | SAK |
|--------|-----------|-----------|-----|
| Screen off/locked | `04...7B...80` | `11223344` | 20 |
| Unlocked | `01FE+random+0000` | `11223344` | 00 |
| Powered off | `04...` fijo | - | 20 |

### 13.3 Apple Wallet DESFire Virtual Card (Hyatt)

Comportamiento observado de la tarjeta Hyatt virtual en iOS:
- Responde a `GET VERSION` (DESFire command `0x60`) con datos validos
- Responde a `GET KEY VERSION` con status correctos
- Bloquea `GET_KEY_SETTINGS`, `GET_DF_NAMES`, `GET_FILE_IDS` sin auth previa
- Responde `0xEE` (comando UX de Apple) con `OPERATION_OK`
- No se puede seleccionar via AID `D2760000850101`
- ATQA `0304`, SAK `20`, FSCI `10` (inusual)

---

## 14. HID Seos y Mobile Access

### 14.1 Arquitectura Seos

- Criptografia simetrica (AES-128)
- Keys diversificadas (NIST SP800-108)
- SIO (Secure Identifier Object) contiene: unique ID, binding al medio, firma, cifrado
- Diversifier enviado cifrado (privacy encryption)
- Session keys derivadas via ECDH (NIST SP 800-56A)
- Mobile usa "MOB Key set" (unico por customer)

### 14.2 Seos en Apple/Google Wallet

| Caracteristica | Detalle |
|---------------|---------|
| Costo | Adicional al fee de Apple/Google |
| Licencias | Minimo 20 usuarios ($50+/anio) |
| Trial Origo | Disponible, no parece expirar |
| Reader Manager | Portal web para aplicar MOB |
| Reader support | Signo, RP40, etc. con firmware SEOS |

### 14.3 Flujo Mobile Access

1. BLE proximity detection (reader anuncia presencia)
2. Seleccion de applet SEOS via NFC
3. Mutual authentication con diversified keys
4. Lectura/escritura de SIO
5. Reader valida SIO con SAM

### 14.4 Limitaciones Moviles

- No se pueden extraer keys del SEOS mobile (se store en SE/TEE)
- El SIO esta cifrado con keys que no estan en el telefono
- Cambiar CSN/diversifier rompe autenticacion
- MOB keys son unicos por customer, atacar solo afecta tu sistema

---

## 15. Programacion NFC en iOS (CoreNFC)

### 15.1 APIs Disponibles

| API | Uso | Disponible |
|-----|-----|-----------|
| `NDEFReaderSession` | Leer/escribir tags NDEF | iOS 11+ |
| `NFCTagReaderSession` | Acceso generico a tags | iOS 13+ |
| `NFCPaymentTagReaderSession` | Leer payment cards (EU) | iOS 26.6+ (EEA) |
| `CardSession` | HCE (EU payments) | iOS 18.1+ (EEA) |

### 15.2 Background Tag Reading

- Solo soporta NDEF messages con URI record
- El primer record debe ser tipo URI
- NDEFReaderSession (iOS 11) puede leer MFC NDEF en "compatibility mode"
- Jewel tags tambien legibles con compatibility mode ON

> [!info] Mifare Classic en iOS
> iOS no soporta escritura de Mifare Classic. Solo lectura NDEF en background (via librerias NXP privadas). NFC Tools app puede leer/escribir NDEF en MFC con "compatibility mode" activado, usando la API legacy `NDEFReaderSession`.

### 15.3 Limitaciones CoreNFC

- Tag object solo valido dentro del callback `connect()`
- No se puede guardar referencia al tag para uso fuera de la sesion
- Sesion vive mientras el sheet esta activo
- Apple bloquea comandos ISO7816 con AIDs de EMV conocidos (SELECT A404)

### 15.4 Apps utiles iOS

| App | Capacidad |
|-----|-----------|
| NFC Tools | Leer/escribir NDEF, raw APDUs (limitado) |
| NXP TagInfo | Info detallada de tags |
| Metrodroid | Leer tarjetas de transito |

---

## 16. Programacion NFC en Android (HCE)

### 16.1 HCE Basico

Android permite emular tarjetas ISO-14443-4 via Host Card Emulation:

```kotlin
class MyHostCardService : HostApduService() {
    override fun processCommandApdu(commandApdu: ByteArray, extras: Bundle?): ByteArray {
        // Process APDU and return response
    }
    override fun onDeactivated(reason: Int) { }
}
```

### 16.2 NDEF Emulation en Android

- Apps legacy en Play Store pueden no funcionar en Android 16/17 (responden `6A82` a SELECT NDEF)
- Posible causa: no manejan SELECT AID correctamente
- Solucion: implementar servicio HCE propio que responda al AID NDEF

### 16.3 Polling Loop Filter (Android 15+)

```xml
<service android:name=".MyHceService">
    <meta-data
        android:name="android.nfc.cardemulation.polling_loop_filter"
        android:resource="@string/polling_filter" />
</service>
```

### 16.4 Frameworks Recomendados

| Framework | Plataformas | Notas |
|-----------|------------|-------|
| React Native + react-native-nfc-manager | iOS + Android | `transceive()` para raw bytes |
| Flutter | iOS + Android + Web | Dart, mas predecible que JS |
| Kotlin nativo | Android | Maximo control |
| nfsee | Android | Scripting JS para APDUs (`https://github.com/nfcim/nfsee`) |

### 16.5 WebNFC

- Solo Chrome/Chromium en Android
- No soporta Mifare Classic (solo NDEF)
- No funciona en iOS
- `https://caniuse.com/webnfc`

---

## 17. Samsung Wallet y FeliCa

### 17.1 Samsung Wallet NFC

- Region-locked por CSC (Country Specific Code)
- Navigo es la unica tarjeta cross-region (via acuerdo Calypso Networks)
- T-Money solo en modelos coreanos
- FeliCa disponible solo en dispositivos vendidos en Japon (via Osaifu-Keitai)
- Suica llegara a todos los Samsung post-2027

### 17.2 Samsung VAS

- Usa AID `OSE.VAS.01` (mismo que Apple)
- Protocolo diferente a Apple VAS y Google Smart Tap
- RSA para v1, EC para v2 "cards"

---

## 18. Multi-Purpose Tap (MPT)

### 18.1 Descripcion

NFC Forum esta desarrollando MPT como sucesor de PPSE y VAS:
- Alternative a PPSE que funciona con apps de pago y no-pago
- VAS universal con capacidad de push de datos desde el reader
- Soporte para receipts, tickets, loyalty

### 18.2 Estado

- Specification en desarrollo
- Google y Apple participan
- Estimado 2+ anios para adopcion masiva
- `https://nfc-forum.org/learn/resources/multi-purpose-tap-improving-the-user-experience/`

---

## 19. Proxmark3 y Dispositivos Moviles

### 19.1 Comandos Utiles

```
hf 14a info
```
Info basica del dispositivo NFC-A.

```
hf 14a list
```
Traza de comunicacion con el dispositivo.

```
hf mfdes info
```
Info DESFire (puede fallar en dispositivos moviles con auth bloqueado).

```
hf mfp rdbl --blk 0 --key 000102030405060708090a0b0c0d0e0f
```
Lectura de bloque MFP (puede dar framing error en moviles).

```
hf 14a config --pla ecp.identity
```
Configura PLA para mDOC.

```
nfc decode -d <hex_data>
```
Decodifica NDEF records.

```
nfc type4a read -v
```
Lee NDEF Type 4A verboso.

### 19.2 Connection via Android

- Usar cliente Termux (no RFIDTools app)
- RFIDTools tiene problemas de conexion post-flash
- Compatible con Android 6 a 14

### 19.3 Samsung Devices NFC Behavior

```
hf 14b info
```
Samsung S8/S9 responde con UID fijo `11 22 33 44` en NFC-B.

---

## 20. Hardware Lectores Compatible con ECP

### 20.1 Lectores Certificados

| Fabricante | Modelo | ECPv1 | ECPv2 | Notas |
|-----------|--------|-------|-------|-------|
| CIRC AB | Serie 2x, 5x | Si | Si | PCSC 2.0 Contactless Amendment. Unico que implementa Annex C correctamente |
| Springcard | Varios | Si | Si | Comandos de alto nivel para ECP. ~$200 |
| HID | Varios (Omnikey) | Si | Oculto | Requiere firmware especial o aprobacion MFI |
| ACS | ACR1222L | No | No | No implementa PCSC Annex C para ECP |

### 20.2 Implementacion de ECP via PCSC

Spec: `http://pcscworkgroup.com/Download/Specifications/pcsc3_v2.02.00_sup2.pdf`

El Annex C del PCSC 2.0 permite transmitir datos raw al campo de forma transparente, necesario para bypass ECP.

### 20.3 Lectores DIY

- PN532 + nfcpy: funciona pero requiere patches
- CLRC663 + lib MFRC630: funcional
- ST25R300: buen rango pero corre a 85+ grados

---

## 21. Por que los sistemas de acceso "UID-only" son inseguros (caso T-Union)

> [!warning] Uso responsable
> Analisis de seguridad. Solo sobre hardware/credenciales propios o con autorizacion; sobre sistemas ajenos es ilegal.

### 21.1 La debilidad: identificacion por UID sin autenticacion

El caso de las tarjetas T-Union en Apple Wallet ilustra **por que un sistema de acceso que solo compara el UID es intrinsecamente inseguro**:

- Un sistema "UID-only" no hace ninguna **autenticacion criptografica**: trata el UID como un secreto, cuando en realidad es un identificador publico y no protegido.
- En express mode, la tarjeta T-Union expone un **UID estatico**. Cualquier credencial cuyo UID coincida con uno inscrito sera aceptada, independientemente de su origen. Por eso un mismo identificador puede aparecer en mas de un portador.
- Esto es exactamente la misma clase de fallo que afecta a EM4100/UID-only en LF/HF: el control de acceso confunde "leo este numero" con "compruebo que el portador es legitimo".

En otras palabras, no es que la tarjeta china sea "magica": es que el lector **no exige nada que un atacante no pueda presentar trivialmente**. La mitigacion correcta es migrar a credenciales con desafio-respuesta (SEOS, Aliro/HomeKey, DESFire con auth), no depender del UID.

### 21.2 Limitaciones y alcance del problema

- La debilidad solo aplica a sistemas basados en UID; los esquemas con autenticacion (ver SEOS/Aliro/HomeKey) no son vulnerables a esto.
- El UID solo es estatico en express mode.
- Apple podria modificar este comportamiento en el futuro, pero la raiz del problema esta en el lector, no en el telefono.

---

## 22. Troubleshooting

### 22.1 Tabla General

| Problema | Solucion |
|----------|----------|
| VAS segfault en macOS ARM64 | Compilar con `-O0` (sin optimizaciones). Bug era `tlvdb_free` prematuro que liberaba memoria antes de usar la clave publica |
| VAS segfault persistente | Recompilar con `-g -Og` para debug, usar LLDB para localizar LOC |
| `hf mfdes info` falla en iPhone | El applet movil bloquea la mayoria de comandos sin auth previa. Solo `GET_VERSION` funciona |
| Parity error al leer tarjeta iOS | La tarjeta virtual responde de forma no estandar a comandos MFP. No es un error del lector |
| BMW charger frita NFC iPhone 15 | Posible problema de tuning/configuracion NFC en iPhone 15 series |
| PN532 timeout con nfcpy | Setear `change_baudrate = False` en `pn532.py` linea 390. Aumentar timeout de `in_communicate_thru` a `0.25-0.3` |
| Adaptador UART chino falla | Los adaptadores azules "prolific" son clones de mala calidad. Mejor usar adaptador rojo CP101 |
| NFC crash en GrapheneOS | Bug ubsan add-overflow en `rw_i93_sm_detect_ndef`. Reportado con backtrace |
| Android 15 Beta NFC roto | Rootear, setear SELinux a permissive antes de primer boot. Bug era NFC module mal ubicado en system |
| AliPay "activation failed" | Completar verificacion de identidad (NFC passport scan o face verify) en Account -> Avatar -> My Namecard |
| iOS NFC sheet aparece al leer con CLRC663 | La app iOS probablemente usa Reader Mode, no HCE. El lector NFC activa CoreNFC automaticamente |
| MCT no puede clonar UID de badge | Posible GDM card con SAK-swap anti-clone activado, o GEN2 con true SAK enforcement |
| Google Wallet bloquea NFC en Pixel 8/9/10 | Observe Mode: dispositivo analiza tipo de lector. Agregar CRTM/ORCA card desactiva esta feature |
| NFC Tools Pro no emula NDEF en Android 16+ | La app no maneja correctamente SELECT AID. Solucion: implementar servicio HCE propio |

### 22.2 Troubleshooting Especifico Proxmark3 + Moviles

| Problema | Solucion |
|----------|----------|
| `iso14443-4 framing error` al leer tarjeta movil | El dispositivo movil envia S-Block WTX que PM3 no espera. Intentar comandos wrapped native (`9060000000`) en vez de native (`60`) |
| DESFire `ILLEGAL_COMMAND_CODE (0x1c)` | Comando no soportado por el applet virtual. El comando `0xEE` solo funciona en Apple Wallet |
| `hf mfp rdbl` parity error | La tarjeta puede estar en estado confuso. Intentar via ISODEP con comandos wrapped |
| Tarjeta Hyatt no seleccionable via AID | No es un DESFire canonico; solo responde a algunos comandos en capa ISODEP |
| `GET_VERSION` diferente entre Clipper y Hyatt | Byte en posicion `0x1a` difiere (`0x1a` vs `0x18`). Son diferentes revisiones del chip/applet |

---

## 23. Referencias y Recursos

### 23.1 Repositorios GitHub

| Repo | Descripcion |
|------|-------------|
| `kormax/apple-vas` | Documentacion completa del protocolo Apple VAS |
| `kormax/apple-home-key-reader` | Lector Home Key con PN532 |
| `kormax/apple-device-as-access-card` | Guia para usar iPhone como tarjeta de acceso |
| `kormax/apple-enhanced-contactless-polling` | ECP examples con PN532/nfcpy |
| `kormax/android-universal-reader` | Apple VAS y Google Smart Tap reader para Android |
| `rednblkx/HomeKey-ESP32` | Home Key lock en ESP32 |
| `openwallet-foundation/multipaz` | Google app para leer mDOCs |
| `nfcim/nfsee` | Scripting NFC via JavaScript en Android |
| `johnmclear/` | Trabajo Aliro + ESPHome |
| `gary-quinn/kmp-nfc` | Kotlin Multiplatform NFC |
| `TheEnbyperor/matter-aliro` | Implementacion parcial Python de Matter Aliro |
| `yly-plusyun/AliroApplet_workspace` | JavaCard applet Aliro |
| `DangerousThings/RawNFC` | App iOS para raw NFC commands via URI |
| `jjyao88/unlock-felica-pixel` | Hack para FeliCa en Pixel global |

### 23.2 Documentacion Tecnica

| Documento | URL |
|-----------|-----|
| Apple Wallet Security Target (gobierno frances) | `https://www.ssi.gouv.fr/uploads/2022/03/anssi-cible-cc-2022_04en.pdf` |
| Apple Platform Security Guide | `https://help.apple.com/pdf/security/en_US/apple-platform-security-guide.pdf` |
| NFC Forum BTSSP | `https://members.nfc-forum.org/resources/AppDocs/NFCForum_AD_BTSSP_1_0.pdf` |
| PCSC 2.0 Annex C | `http://pcscworkgroup.com/Download/Specifications/pcsc3_v2.02.00_sup2.pdf` |
| NXP AN10927 (UID randomization) | `https://www.nxp.com/docs/en/application-note/AN10927.pdf` |
| ISO 7816-4 Smart Card APDU | `https://en.wikipedia.org/wiki/Smart_card_application_protocol_data_unit` |
| ISO 7816-4 Commands | `https://cardwerk.com/smart-card-standard-iso7816-4-section-6-basic-interindustry-commands/` |
| Calypso Functional Spec | `https://www.innovatron.fr/CalypsoFuncSpecification.pdf` |
| ACOS6-SAM Reference Manual | `https://www.cardlogix.com/wp-content/uploads/ACOS6-SAM-Card-Secure-Access-Module-Reference-Manual.pdf` |
| Apple HCE documentation | `https://developer.apple.com/support/hce-payment-transactions-in-payment-apps/` |
| Apple CardSession API | `https://developer.apple.com/documentation/corenfc/cardsession/` |
| Apple NFC SE Platform | `https://developer.apple.com/support/nfc-se-platform/` |
| Android Polling Loop Filter | `https://developer.android.com/reference/android/nfc/cardemulation/CardEmulation#registerPollingLoopFilterForService` |
| Android Keystore (KeyMint/StrongBox) | `https://developer.android.com/privacy-and-security/keystore#ImportingEncryptedKeys` |
| Google Wallet Access Guide | `https://developer.apple.com/support/nfc-se-platform/` |
| NFC Forum NFC 15 Release | `https://nfc-forum.org/nfc-release-15` |
| Aliro 1.0 Announcement | `https://csa-iot.org/newsroom/introducing-aliro-1-0-a-unified-standard-to-transform-the-access-control-ecosystem/` |
| EMV SDA Overview | `https://www.openscdp.org/scripts/tutorial/emv/sda.html` |
| EMV DDA Overview | `https://www.openscdp.org/scripts/tutorial/emv/dda.html` |
| EMV CA Public Keys | `https://www.eftlab.com/knowledge-base/list-of-ca-public-keys` |
| Android NFC NCI proprietary | `https://source.android.com/docs/core/connect/android-proprietary-nci-commands` |

### 23.3 Blog Posts y Articulos

| Tema | Referencia |
|------|-----------|
| Home Key reverse engineering | Blog chino: `https://blog.csdn.net/mmmx777?type=blog` |
| NFC Forum MPT | `https://nfc-forum.org/learn/resources/multi-purpose-tap-improving-the-user-experience/` |
| HID CP1000 Vulnerabilities | `https://www.securityinfowatch.com/access-identity/article/53095490/hid-divulges-vulnerabilities-to-its-iclass-se-cp1000-encoder` |
| NGate Android malware | `https://www.welivesecurity.com/en/eset-research/ngate-android-malware-relays-nfc-traffic-to-steal-cash/` |
| Vipps MobilePay HCE | `https://vippsmobilepay.com/en/news/2024/12/09/vippsmobilepay-launches-the-worlds-first-alternative-to-apple-pay-on-iphone` |
| UniFi Touch Pass | `https://ui.com/us/en/door-access/touch-pass` |
| Kastle Aliro badges | `https://www.kastle.com/kastle-unveils-first-corporate-badge-in-google-wallet-that-will-support-the-aliro-interoperability-standard/` |
| Akiles HCE access control | `https://akiles.app/` |
| SafeTrust FIDO2 en Wallet | `https://www.safetrust.com/blog/safetrust-brings-fido2-authentication-to-apple-wallet/` |

### 23.4 Herramientas Recomendadas

| Herramienta | Uso |
|------------|-----|
| ACS ACOS6 SDK | Aprendizaje de smart cards, SAM, transacciones seguras |
| ACS ACR890 terminal | Terminal movil con NFC + LCD |
| ACS ACR1222L | Lector NFC con LCD, 3 SAM slots |
| Omnikey 6121 | Lector con SAM para server-side |
| CIRC AB readers | Lector PCSC con soporte ECP nativo |
| Telpo Android terminal | Terminal Android para apps NFC |
| React Native + NFC Manager | Desarrollo cross-platform NFC |
| Flutter + subspace relay | Framework alternativo multi-plataforma |

---

> [!info] Crosslinks
> - [[RFID Proxmark3]] -- Comandos generales Proxmark3
> - [[Mifare]] -- Detalle de tarjetas Mifare Classic/Plus/DESFire
> - [[ISO 14443]] -- Protocolos base NFC-A/B
> - [[HID iClass Seos]] -- Detalle de Seos y Mobile Access
> - [[Apple Wallet]] -- Detalle del ecosistema Wallet de Apple
> - [[FeliCa]] -- Protocolo FeliCa y Osaifu-Keitai
> - [[NDEF]] -- NDEF records y tipos MIME
> - [[EMV]] -- Protocolos de pago contactless
> - [[Calypso]] -- Tarjetas de transito Calypso