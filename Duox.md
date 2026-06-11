---
title: MIFARE DUOX
aliases:
  - DUOX
  - MIFARE DUOX
  - MF3E(H)x3
  - MIFARE DUOX EV3
  - hf mfduox
  - hf mfd
tags:
  - Duox
  - RFID
  - access-control
  - NFC
  - MIFARE
  - DESFire
  - asymmetric-crypto
  - ECC
  - LEAF
  - VDE
  - EV-charging
  - NXP
date: 2026-06-08
---

# MIFARE DUOX

> [!warning] Uso responsable
> Esta nota documenta investigación de seguridad, análisis técnico y modelos de amenaza sobre sistemas RFID/NFC/PACS. Úsala solo en laboratorio, hardware propio o entornos con autorización explícita. No debe aplicarse sobre sistemas ajenos, activos o en producción.

---

## Tabla de Contenidos

- [[#1. Visión General]]
- [[#2. Identificación del Chip - MF3E(H)x3]]
- [[#3. Arquitectura y Compatibilidad ISO 7816]]
- [[#4. Gestión de Claves Asimétricas]]
- [[#5. Comandos de Soporte Criptográfico]]
- [[#6. Comandos de Carga de Vehículos Eléctricos (EV Charging / VDE)]]
- [[#7. Comando de Verificación de Originalidad (Originality Check)]]
- [[#8. Diferencias respecto a MIFARE DESFire EV3]]
- [[#9. Certificados en Tarjetas DUOX (Formato ASN.1)]]
- [[#10. Ecosistema LEAF Community]]
- [[#11. Comandos Proxmark3 para DUOX]]
- [[#12. Discusión de Diseño CLI en Proxmark3]]
- [[#13. Datasheet y Recursos Oficiales]]
- [[#14. Proveedores y Adquisición de Tarjetas]]
- [[#15. Troubleshooting]]
- [[#16. Hardware de Demo y Lectores]]
- [[#17. Referencias y Enlaces Externos]]

---

## 1. Visión General

**MIFARE DUOX** (chip **MF3E(H)x3**) es la nueva generación de tarjetas NFC de NXP, presentada como una evolución de la línea [[DESFire]] / [[MIFARE]]. Aporta autenticación asimétrica basada en **ECC** (Elliptic Curve Cryptography) manteniendo compatibilidad parcial con el ecosistema DESFire EV2/EV3.

> [!info] Nombre y posicionamiento
> DUOX se percibe en la comunidad como esencialmente un **"DESFire EV4"** renombrado para marcar la ruptura con el legado (eliminación de D40/EV1, MIFARE Classic mapping, etc.). El nombre "DUOX" refleja el soporte dual simétrico + asimétrico.


---

## 2. Identificación del Chip - MF3E(H)x3

El chip interno de las tarjetas MIFARE DUOX se designa **MF3E(H)x3**.

> [!tip] Datasheet público disponible
> NXP publico un **Short Data Sheet (SDS)** de 449 paginas en:
> `https://www.nxp.com/docs/en/data-sheet/MF3E(H)x3_SDS.pdf`

---

## 3. Arquitectura y Compatibilidad ISO 7816

DUOX implementa compatibilidad con [[ISO 7816 - Smartcards]] / IEC 7816-4.

### 3.1 Estructura de archivos soportada

- Seleccion por **File ID** o por **DF name**
- Estructura de mensajes **APDU** completa

### 3.2 Codigos INS soportados

| INS Code | Nombre | Función |
|---|---|---|
| `A4` | SELECT FILE | Seleccion de archivo |
| `B0` | READ BINARY | Lectura binaria |
| `D6` | UPDATE BINARY | Escritura/actualizacion binaria |
| `B2` | READ RECORDS | Lectura de registros |
| `E2` | APPEND RECORD | Agregar registro |
| `84` | GET CHALLENGE | Obtener challenge (fuente de random generico) |
| `87` | GENERAL AUTHENTICATE | Autenticacion general |
| `88` | INTERNAL AUTHENTICATE | Autenticacion interna (challenge-response asimetrico) |

> [!warning] `INTERNAL AUTHENTICATE` (INS 88) es nuevo y central para el protocolo de originalidad asimetrico de DUOX. Reemplaza al AES Originality Check de EV3.

---

## 4. Gestión de Claves Asimétricas

DUOX introduce un conjunto de comandos dedicados a la gestion de claves asimetricas:

### 4.1 Comandos de gestion de claves

| Comando | Descripcion |
|---|---|
| `ManageKeyPair` | Crea o actualiza una entrada de clave privada generando un par de claves o importando una clave privada |
| `ManageCARootKey` | Crea o actualiza una entrada de clave publica para almacenar un `KeyID.CARootKey` |
| `ExportKey` | Exporta el valor de la clave publica de un `KeyID.CARootKey` |
| `GetKeySettings` | Retorna `PICCKeySettings` o `AppKeySettings` (configuracion a nivel PICC o aplicacion). Tambien retorna el numero de claves configuradas para la aplicacion si aplica |

> [!info] Flujo de confianza
> El modelo de confianza se basa en certificados X.509 firmados con ECC (seccion 9). La raiz de confianza se descubre automaticamente a traves de la carpeta `duox_trust` en Proxmark3.

---

## 5. Comandos de Soporte Criptográfico

### 5.1 CryptoRequest (generico)

| Comando | Descripcion |
|---|---|
| `CryptoRequest` | Ejecuta una operacion criptografica generica. Definicion de API generica con codigos de error comunes. Las operaciones especificas se definen mediante subcomandos dedicados |

### 5.2 Subcomandos

| Subcomando | Descripcion |
|---|---|
| `CryptoRequest_ECCSign` | Genera firma ECC. Soporta firmar un hash precomputado o datos raw (la tarjeta calcula el hash al vuelo). Para datos raw puede operar en modo one-shot o mediante mecanismo init-update-final para datos grandes |
| `CryptoRequest_Echo` | Retorna los datos proporcionados en el comando. Permite probar la interfaz de comunicacion |

> [!tip] init-update-final
> El mecanismo **init-update-final** permite firmar grandes volumenes de datos en multiples pasos, similar al patron usado en APIs criptograficas de software (como OpenSSL EVP).

---

## 6. Comandos de Carga de Vehículos Eléctricos (EV Charging / VDE)

DUOX incluye comandos dedicados para el estandar **VDE-AR** de carga segura de vehiculos electricos:

| Comando | Descripcion |
|---|---|
| `VDE_ReadData` | Lee datos de `FileType.StandardData` con `FileNo 0x00` o `0x01` |
| `VDE_WriteData` | Escribe datos a `FileType.StandardData` con `FileNo 0x01`, y opcionalmente bloquea el archivo |
| `VDE_ECDSASign` | Genera una firma ECDSA sobre un challenge de 32 bytes |

> [!info] Contexto
> Estos comandos estan orientados al caso de uso de **Plug & Charge** para vehiculos electricos, donde la tarjeta actua como credential de autenticacion del conductor ante el cargador.

---

## 7. Comando de Verificación de Originalidad (Originality Check)

| Comando | Descripcion |
|---|---|
| `ISOInternalAuthenticate` | Para el procedimiento asimetrico de Originality Check, se usa la autenticacion unilateral de tarjeta via `ISOInternalAuthenticate` |

> [!warning] Cambio respecto a EV3
> El AES-based Originality Check y el Originality Check basado en firma ECDSA estatica de EV3 han sido **reemplazados** por un protocolo challenge-response basado en ECC en DUOX. Esto es un cambio fundamental en el modelo de verificacion de originalidad.

---

## 8. Diferencias respecto a MIFARE DESFire EV3

Las siguientes funcionalidades de [[DESFire]] EV3 **no estan soportadas** en DUOX:

| Funcionalidad eliminada | Detalle                                                                                                                                                                                                                                                                                                    |
|---|---|
| Autenticacion D40/EV1 y secure messaging | Incluye la autenticacion basada en ISO/IEC 7816-4. Solo se conserva `ISOGetChallenge` como fuente de random generico. Para autenticacion simetrica solo se soporta EV2 auth + secure messaging. El secure messaging EV2 tambien se usa como canal seguro tras autenticacion ECC mutual o reader-unilateral |
| AES Originality Check y ECDSA estatico | Reemplazados por protocolo ECC challenge-response                                                                                                                                                                                                                                                          |
| Privacy / Virtual Card Selection | Eliminado `AuthVCMandatory` y `AuthPCMandatory` (duda abierta en comunidad: si la causa fueron patentes, complejidad de re-implementacion con ECC, o falta de uso)                                                                                                                                                                                       |
| Soporte MIFARE Classic mapping | El mapeo de [[MIFARE]] Classic soportado en DESFire EV3 se elimina                                                                                                                                                                                                                                         |
| PICCMasterKey 2TDEA por defecto | En fabrica, el `PICCMasterKey` se configura como clave **AES128** en vez de **2TDEA**                                                                                                                                                                                                                      |
| DES como algoritmo | Reemplazado por **AES256**                                                                                                                                                                                                                                                                                 |

> [!tip] La eliminacion de la comprobacion de proximidad obligatoria se considera razonable
> Solo interesa al lector realizarla, asi que puede seguir haciendose si es necesario.

> [!warning] Sobre el modo privacy eliminado
> En la comunidad se ha cuestionado la eliminacion del modo privacy, barajando como posibles causas: patentes, la falta de voluntad de re-implementarlo para funcionar con ECC, el deseo de no responder a todos los AID SELECT, o simplemente su escaso uso. No hay respuesta definitiva de NXP. **Estado:** duda abierta.

---

## 9. Certificados en Tarjetas DUOX (Formato ASN.1)

### 9.1 Estructura de archivos PICC en fabrica

Al entregar, las tarjetas DUOX (tanto VDE como normales) contienen **2 archivos pre-programados** dentro de la aplicacion PICC:

**Comando para listar archivos sin autenticacion:**

```
hf mfdes lsfiles --aid 000000 --no-auth
```

**Salida:**

```
------------------------------------------ File list -----------------------------------------------------
ID |ISO ID| File type            | Mode  | Rights: raw, r w rw ch    | File settings
----------------------------------------------------------------------------------------------------------
00 | ef00 | 0x00 Standard data   | Full  | 3000, key3 key0 key0 key0 | Size 384 / 0x180
01 | ef01 | 0x00 Standard data   | Full  | e000, free key0 key0 key0 | Size 384 / 0x180
```

> [!info] Archivos especiales
> Estos archivos **no cuentan** hacia el limite de memoria de la tarjeta, lo que indica que son archivos especiales gestionados por el chip. Descubrimiento de kormax.

**Comando para verificar memoria libre:**

```
hf mfdes freemem --no-auth
```

**Salida:**

```
Free memory [0x001400] 5120 bytes
```

### 9.2 Formato del certificado ASN.1

Cada archivo contiene un **certificado X.509 codificado en ASN.1** con padding de ceros al final.

**Estructura del certificado (campos publicados con datos sensibles reemplazados):**

```
308201503081f7a0030201020206000000000000300a06082a8648ce3d0403023046310c300a060355040a0c034e5850311d301b06035504030c144e5850204f72696720526f6f7443417645323030311730150603550405130e3030303030303030303030303030301e170d3234303931383030303030305a170d3434303931383030303030305a301931173015060355040d0c0e30344130303030313037303030313059301306072a8648ce3d020106082a8648ce3d0301070342000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000300a06082a8648ce3d0403020348000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
```

**Campos del certificado:**

| Campo | Valor (ejemplo) |
|---|---|
| Algoritmo de firma | ECDSA con SHA-256 (`2a8648ce3d040302`) |
| Emisor (Issuer) | NXP, NXP Orig Root CAvE200 |
| Sujeto (Subject) | Numero de serie de la tarjeta (ej: `04A0000107001`) |
| Curva ECC | P-256 (`2a8648ce3d030107`) |
| Clave publica | 64 bytes unicos por tarjeta (zeroed en el ejemplo) |
| Firma | 72 bytes (zeroed en el ejemplo) |
| Validez | 20 anos (ej: 2024-09-18 a 2044-09-18) |

> [!warning] Clave publica por tarjeta
> La clave publica ECC es unica por tarjeta. En discusiones de comunidad surgio el debate de si conviene ocultar esta clave: un punto de vista la censuro por considerarla unica y propia de la tarjeta, mientras que otro senalo que, al tratarse de una clave publica, no era necesario ocultarla.

### 9.3 Formatos de certificado encontrados

En un caso practico se han documentado **3 formatos diferentes** de certificados hasta la fecha:

1. **Certificado PICC** - X.509 raw en archivo
2. **Certificado EV Charging (VDE)** - Formato "segun GlobalPlatform", requiere logica extra para parsear
3. **Certificados con header de 3 bytes** - Archivos que pueden incluir un header de 3 bytes (contiene length) antes del X.509 raw

> [!warning] Fragmentacion de formatos
> Observacion de comunidad sobre la variedad de formatos de certificado: es previsible que los distintos actores del ecosistema introduzcan mas variantes y sorpresas en el futuro.

---

## 10. Ecosistema LEAF Community

### 10.1 LEAF Verified

**LEAF** (Wavelynx) es la primera implementacion turnkey de DUOX para credential issuance.

- Producto: **LEAF Verified** - `https://www.leaf-community.com/products/leaf-verified`
- Demo code: `https://github.com/LEAF-Community/leaf-verified-device-onboarding-guide/blob/main/detect_and_select.py`
- Usa el nuevo comando `INTERNAL_AUTHENTICATE` donde se envia un challenge y la tarjeta lo firma

### 10.2 LEAF y DUOX sin LEAF

> [!tip] No necesitas LEAF para crypto asimetrica con DUOX
> No es necesario LEAF para hacer criptografia asimetrica con DUOX. Se puede usar su formato de certificado con tarjetas en blanco, o definir uno propio, siempre que se tenga control del firmware del lector para anadir el soporte correspondiente.

### 10.3 Modelo de confianza LEAF

| Escenario | Requisito |
|---|---|
| Usar formato LEAF con tarjetas propias | Control del firmware del lector + parseo de certificados LEAF |
| Soportar credenciales emitidas por LEAF | Secure element certificado y provisionado por Wavelynx/LEAF |
| Solo verificar identidad | Confiar en certificado raiz LEAF, parsear, y verificar firma ECC |

### 10.4 Enterprise App LEAF

- AID de la aplicacion enterprise: `F51CD7`
- Un representante de LEAF informo que **nadie ha solicitado claves personalizadas** aun, por lo que la Enterprise App nunca ha sido usada y ningun lector puede leerla todavia.

### 10.5 Adquisicion de tarjetas LEAF

| Metodo | Detalle                                                                                                 |
| ------------------- | ------------------------------------------------------------------------------------------------------- |
| Sample pack via web | Se puede solicitar en la web de LEAF, pero el proceso es manual. En un caso practico se reporto una espera de 1-2 meses en recibir respuesta. |
| Compra directa | ~$200 por 25 credenciales (Badiki).                                                                     |
| Envio internacional | Dentro de EU: ~7 dias via FedEx (PL a DE). Fuera de EU requiere re-shipper.                             |

---

## 11. Comandos Proxmark3 para DUOX

### 11.1 Comandos existentes (modulo mfdes)

Los comandos de [[DESFire]] existentes funcionan parcialmente con DUOX dado que comparten el mismo protocolo base.

| Comando | Parametro | Descripcion                                             |
| ------------------ | ------------------------ | ------------------------------------------------------- |
| `hf mfdes lsfiles` | `--aid 000000 --no-auth` | Lista archivos de la aplicacion PICC sin autenticacion  |
| `hf mfdes freemem` | `--no-auth` | Muestra memoria libre de la tarjeta                     |
| `hf mfdes leaf` | (ver help) | Comando anadido para verificacion de certificados LEAF |

### 11.2 Flujo de verificacion de certificado con Proxmark3

El flujo completo (que el cliente **no tiene** como comando one-shot aun):

1. Leer certificado on-card (archivo PICC)
2. Validar certificado contra root CA
3. Extraer clave publica de la tarjeta del certificado
4. Challenge la clave con `INTERNAL_AUTHENTICATE`

> [!tip] Verificacion manual paso a paso
> Para verificar un certificado LEAF:
> 1. No uses la clave publica del repositorio GitHub de LEAF directamente
> 2. Usa la **clave publica extraida del certificado on-card** de la tarjeta
> 3. Esa clave publica si verifica correctamente

### 11.3 Comando en desarrollo (PR de kormax)

kormax prepara un PR que:
- **Deprecara** `hf mfdes leaf` (comando)
- Creara un comando generico que maneje todos los tipos de certificado:
  - Certificados EV Charging (VDE)
  - Certificados PICC
  - Certificados de originalidad
- Descubrira automaticamente la raiz de confianza a traves del contenido de la carpeta `duox_trust`

---

## 12. Discusión de Diseño CLI en Proxmark3

### 12.1 Posturas enfrentadas

La comunidad debatio como integrar los comandos DUOX en Proxmark3:

|     | Postura                                         | Argumento                                                                                                                                                              |
| --- | ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|     | Integrar en `hf mfdes` (o renombrar a `hf mfd`) | DUOX es esencialmente el mismo protocolo. Mismo `info`, misma auth simetrica, mismos comandos de archivos. Separar fuerza al usuario a cambiar entre dos subconjuntos. |
|     | Evitar duplicacion                              | DUOX se percibe realmente como un DESFire EV4. Una duplicacion completa seria un desperdicio y resultaria confuso que la mitad de las cosas usaran `mfdes` y la otra mitad algo diferente.      |
|     | Config basada en GetVersion                     | `hf mfdes config` que se rellene con un GetVersion para ajustar defaults automaticamente.                                                                              |
|     |                                                 |                                                                                                                                                                        |

### 12.2 Problemas de compatibilidad con comandos existentes

- **Default keys cambiaron**: PICCMasterKey ahora AES128 (no 2TDEA)
- **DES eliminado, AES256 en su lugar**: Los defaults de algunos comandos `mfdes` quedan desalineados
- **Solucion propuesta**: Un chequeo de `GetVersion` que ajuste el algoritmo y clave por defecto segun el tipo de tarjeta detectado

### 12.3 Propuesta de prefijo

| Propuesta | Significado | Ventaja | Desventaja |
|---|---|---|---|
| `hf mfdes` | Actual, sin cambios | Compatibilidad total | Comandos cada vez mas complejos |
| `hf mfd` | MF D(UOX) o MF D(ESFire) | Unifica ambos bajo un prefijo | Rompe muscle memory |
| `hf mf duox` | Modulo separado | CLI limpio | Duplicacion de codigo |

> [!info] Estado actual
> Se anadio `hf mfdes leaf`. Se trabaja en un PR que lo deprecara. En la comunidad se ha mostrado disposicion a refactorizar el codigo DESFire y crear `cmdhfmfduox` como fuente CLI separada si resulta mas limpio.

---

## 13. Datasheet y Recursos Oficiales

### 13.1 Datasheet

| Recurso | URL |
|---|---|
| MF3E(H)x3 Short Data Sheet (SDS) - 449 paginas | `https://www.nxp.com/docs/en/data-sheet/MF3E(H)x3_SDS.pdf` |
| Application Note AN14223 (menciona Proxmark3, trazas VDE) | `https://www.nxp.com/docs/en/application-note/AN14223.pdf` |

### 13.2 Recursos de la comunidad

| Recurso | URL | Descripcion |
|---|---|---|
| LEAF Verified - producto | `https://www.leaf-community.com/products/leaf-verified` | Primera implementacion turnkey DUOX |
| LEAF Demo Code (detect_and_select.py) | `https://github.com/LEAF-Community/leaf-verified-device-onboarding-guide/blob/main/detect_and_select.py` | Ejemplo de INTERNAL_AUTHENTICATE con DUOX |
| Springcard VDE Demo | `https://tech.springcard.com/2025/secure-ev-charging-cards-a-practical-demo-with-springcard-couplers-and-mifare-duox/` | Demo de lectura DUOX con feature set VDE EV Charging |

### 13.3 Otras fuentes de informacion

| Fuente | Descripcion |
|---|---|
| **TapLinx SDK** (NXP) | Permite leer (probablemente todos) los comandos que acepta la tarjeta, con descripcion vaga y parametros. No incluye formato binario a menos que se haga RE del codigo Java/Swift. |
| **Sniffing** | Para comandos que solo usan MAC (no full encryption), es trivial capturarlos al vuelo. |

> [!tip] Datasheet publico
> Se valora en comunidad que disponer del datasheet de forma publica es muy util: el SDS de 449 paginas es publico y contiene la descripcion de alto nivel de los nuevos comandos y su enumeracion.

---

## 14. Proveedores y Adquisición de Tarjetas

### 14.1 Fuentes confirmadas

| Proveedor | URL | Precio | Notas                                                                                        |
|---|---|---|---|
| **idcardcenter.eu** | `https://idcardcenter.eu/mifare-duox-cards/mifare-duox-card,342.html` | ~14 EUR (tarjeta suelta) | Empresa europea establecida. Envio solo dentro de EU. Re-shipper necesario para fuera de EU. |
| **LEAF Community** | `https://www.leaf-community.com` | ~$200 por 25 credenciales | Sample packs disponibles pero proceso lento/manual. Envio via FedEx.                         |
| **idcardcenter.eu (Polonia)** | Via enlace arriba | - | Caso practico: pedido de 4 tarjetas, ~7 dias FedEx PL->DE                                                    |

### 14.2 Detalles de envio

| Ruta | Metodo | Coste | Tiempo |
|---|---|---|---|
| Dentro de EU | FedEx | - | ~7 dias |
| NL -> Internacional | PostNL track & trace | ~14 EUR | Lento actualmente (segun PostNL) |
| NL -> Internacional | PostNL sin tracking | ~5 EUR | - |
| LEAF -> Internacional | FedEx | - | ~7 dias |

> [!warning] Envio a Australia
> Se reporta que idcardcenter.eu no envia a Australia.

---

## 15. Troubleshooting

### 15.1 Tabla de problemas y soluciones

| #   | Problema                                                                           | Contexto                                                                      | Solucion                                                                                                                                                                         |
| --- | ---------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Verificacion de certificado LEAF falla usando clave publica del repositorio GitHub | Caso practico: se intento verificar con el hex del Root Cert de `detect_and_select.py`       | **Usar la clave publica extraida del certificado on-card** en vez de la del repositorio. La clave del certificado de la tarjeta es la que verifica correctamente.                |
| 2   | Formato de hex del Root Cert no valido                                             | Duda planteada: si era necesario cambiar el formato del hex                             | El formato es correcto -- el comando sigue ejecutandose y fallaria al parsear el punto EC si no lo fuera. El problema estaba en la clave usada para verificar, no en el formato. |
| 3   | Cliente Proxmark3 no tiene comando one-shot para verificacion completa             | Flujo LEAF requiere leer cert + validar contra root + extraer key + challenge | Proceso manual paso a paso. kormax trabaja en un PR para unificar todo en un solo comando generico.                                                                                    |
| 4   | Defaults de comandos `mfdes` desalineados con DUOX                                 | PICCMasterKey ahora AES128 (no 2TDEA), DES reemplazado por AES256             | Propuesta: anadir chequeo de `GetVersion` para ajustar algoritmo y clave por defecto segun tipo de tarjeta.                                                                      |
| 5   | 3 formatos de certificado diferentes encontrados                                   | PICC, VDE (GlobalPlatform), y certificados con header de 3 bytes              | Pendiente de implementacion en Proxmark3. Se planea manejar todos en un comando generico con deteccion automatica de formato.                                                    |
| 6   | Enterprise App LEAF (F51CD7) no legible por ningun lector                          | Nadie ha solicitado claves personalizadas aun                                 | Estado pendiente hasta que alguien implemente claves custom.                                                                                                                     |
| 7   | Lectores HID bio con interferencia                                                 | Signo reader causa lecturas "flakey" en reader bio cercano                    | Problema de interferencia fisica entre lectores proximity instalados en proximidad.                                                                                              |
| 8   | Wavelynx reader brickeado durante firmware upgrade                                 | Caso practico: se brickeo un lector Wavelynx durante una actualizacion de firmware                                                   | RMA con el fabricante.                                                                                                                                                           |

---

## 16. Hardware de Demo y Lectores

### 16.1 Setup de demo (caso practico)

Caja de demo documentada en comunidad, con:

| Componente | Detalle |
|---|---|
| HID Bio reader | Conectado via Wiegand + REX |
| HID Signo reader | Multidrop OSDPv2 con secure channel |
| HID Multiclass reader | Multidrop OSDPv2 con secure channel |
| Aero X1100C | Controlador de acceso |
| Mini-PC | En la caja de demo |
| Network switch | En la caja de demo |
| Maglock (puerta negra) | Controlado por bio reader via Wiegand |
| Electric strike (puerta blanca) | Controlado por Signo/Multiclass via OSDPv2 |
| Push-to-exit | Lateral de la caja |

### 16.2 Lectores y herramientas mencionadas

| Herramienta | Contexto |
|---|---|
| **Proxmark3** | Mencionado en AN14223 de NXP como herramienta de referencia |
| **Flipper Zero** | Tambien mencionado en AN14223 |
| **Chameleon** | Mencionado en discusiones de comunidad |
| **iCopy** | Mencionado en discusiones de comunidad |
| **Springcard Couplers** | Usados en demo VDE de Springcard |
| **Wavelynx readers** | Lectores del ecosistema LEAF |

---

## 17. Referencias y Enlaces Externos

### 17.1 Documentacion NXP

- [MF3E(H)x3 Short Data Sheet](https://www.nxp.com/docs/en/data-sheet/MF3E(H)x3_SDS.pdf)
- [AN14223 - Application Note con trazas VDE y menciones a Proxmark3](https://www.nxp.com/docs/en/application-note/AN14223.pdf)

### 17.2 LEAF Community

- [LEAF Verified Product](https://www.leaf-community.com/products/leaf-verified)
- [LEAF Demo Code - detect_and_select.py](https://github.com/LEAF-Community/leaf-verified-device-onboarding-guide/blob/main/detect_and_select.py)

### 17.3 Springcard

- [Secure EV Charging Cards Demo](https://tech.springcard.com/2025/secure-ev-charging-cards-a-practical-demo-with-springcard-couplers-and-mifare-duox/)

### 17.4 Proveedores

- [idcardcenter.eu - MIFARE DUOX Cards](https://idcardcenter.eu/mifare-duox-cards/mifare-duox-card,342.html)

---

## Crosslinks

Temas relacionados en el vault:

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