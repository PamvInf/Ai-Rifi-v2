---
title: CIPURSE - Open Standard for Public Transport
aliases:
 - CIPURSE
 - OSPT
 - CIPURSE T-mobilitat
 - CIPURSE Proxmark3
tags:
 - CIPURSE
 - OSPT
 - transit
 - Proxmark3
date: 2026-06-08
---

# CIPURSE - Open Standard for Public Transport

> [!warning] Uso responsable
> Esta nota documenta investigación de seguridad, análisis técnico y modelos de amenaza sobre sistemas RFID/NFC de transporte y pago. Úsala solo en laboratorio, hardware propio o entornos con autorización explícita. No debe usarse para manipular saldos, evadir pagos, clonar credenciales de terceros ni obtener beneficio económico, ni sobre sistemas ajenos, activos o en producción.

---

## Comandos Proxmark3 para CIPURSE

### Comando principal: `hf ci info`

| Comando | Parametro | Descripcion |
| ------------- | --------- | ----------------------------------------------------- |
| `hf ci info` | - | Detecta y muestra informacion completa de una tarjeta CIPURSE. Lee el MasterFile, Info File y datos de la capa ISO 14443. |
| `hf mfu info` | - | Sugerido como comando alternativo cuando `hf ci info` muestra el hint. Puede dar informacion adicional sobre la capa inferior. |

> [!warning] Comando sugerido
> Proxmark3 muestra el hint: `try hf mfu info` tras ejecutar `hf ci info`. Esto se debe a que la capa de transporte es compatible con comandos ISO 14443-4 (tipo A), similar a las etiquetas ultralight. Ejecutar `hf mfu info` puede proporcionar datos complementarios.

---

## Salida de `hf ci info` - Ejemplo 1

**Origen:** Tarjeta de papel T-mobilitat de Barcelona (caso practico reportado en comunidad)


```
[usb] pm3 --> hf ci info

[+] UID: 05 69 61 BE 83 03 E9
[+] ATQA: 00 44
[+] SAK: 20 [1]
[+] MANUFACTURER: Infineon Technologies AG Germany
[=] -------------------------- ATS --------------------------
[+] ATS: 10 78 73 60 00 2A 26 A7 A1 14 80 41 00 AA B6 22 [ 3A 00 ]
[=] 10............... TL length is 16 bytes
[=] 78............ T0 TA1 is present, TB1 is present, TC1 is present, FSCI is 8 (FSC = 256)
[=] 73......... TA1 different divisors are supported, DR: [2, 4], DS: [2, 4, 8]
[=] 60...... TB1 SFGI = 0 (SFGT = (not needed) 0/fc), FWI = 6 (FWT = 262144/fc)
[=] 00... TC1 NAD is NOT supported, CID is NOT supported

[=] -------------------- Historical bytes --------------------
[+] 2A26A7A114804100AAB622 - *&....A..."

[?] Hint: try `hf mfu info`

[=] ------------------- CIPURSE Info --------------------
[=] MasterFile exist and can be selected.
[=] Info file ( ok )
[=] # | bytes | ascii
[=] ---+-------------------------------------------------+-----------------
[=] 00 | 02 02 01 01 00 00 00 00 05 03 69 61 BE 83 03 E9 | ..........ia....
[=] 01 | 00 00 00 00 20 84 5F 8A 00 00 82 2C 1B FF DE 70 | .... ._....,...p
[=] 02 | 00 00 01 01 00 43 32 4C | .....C2L

[=] --- CIPURSE Information---------------------
[=] Version........ v2.2
[=] Perso.......... filesystem
[=] Profile........ L
[=] Manufacturer... Infineon Technologies AG Germany
[=]
[=] Application `AF F1` selected successfully
[=] Unknown AID and MasterFile can be selected. Maybe CIPURSE card in the perso state
```

### Datos extraidos - Ejemplo 1

| Campo | Valor |
| -------------- | ---------------------------------- |
| UID | `05 69 61 BE 83 03 E9` |
| ATQA | `00 44` |
| SAK | `20` [1] |
| Fabricante | Infineon Technologies AG Germany |
| ATS completa | `10 78 73 60 00 2A 26 A7 A1 14 80 41 00 AA B6 22` |
| Historical bytes | `2A26A7A114804100AAB622` |
| Version CIPURSE| v2.2 |
| Perso state | filesystem |
| Profile | L |
| AID seleccionado | `AF F1` |

---

## Salida de `hf ci info` - Ejemplo 2

```
[usb] pm3 --> hf ci info

[+] UID: 05 69 D1 A2 B1 03 E9
[+] ATQA: 00 44
[+] SAK: 20 [1]
[+] MANUFACTURER: Infineon Technologies AG Germany
[=] -------------------------- ATS --------------------------
[+] ATS: 10 78 73 60 00 2A 26 A7 A1 14 80 41 00 88 A5 10 [ 21 00 ]
[=] 10............... TL length is 16 bytes
[=] 78............ T0 TA1 is present, TB1 is present, TC1 is present, FSCI is 8 (FSC = 256)
[=] 73......... TA1 different divisors are supported, DR: [2, 4], DS: [2, 4, 8]
[=] 60...... TB1 SFGI = 0 (SFGT = (not needed) 0/fc), FWI = 6 (FWT = 262144/fc)
[=] 00... TC1 NAD is NOT supported, CID is NOT supported

[=] -------------------- Historical bytes --------------------
[+] 2A26A7A11480410088A510 - *&....A....

[?] Hint: try `hf mfu info`

[=] ------------------- CIPURSE Info --------------------
[=] MasterFile exist and can be selected.
[=] Info file ( ok )
[=] # | bytes | ascii
[=] ---+-------------------------------------------------+-----------------
[=] 00 | 02 02 01 01 00 00 00 00 05 03 69 D1 A2 B1 03 E9 | ..........i.....
[=] 01 | 00 00 00 00 22 01 00 4A 00 00 82 2C 17 FF DF F9 | ...."..J...,....
[=] 02 | 00 00 01 01 00 43 32 4C | .....C2L

[=] --- CIPURSE Information---------------------
[=] Version........ v2.2
[=] Perso.......... filesystem
[=] Profile........ L
[=] Manufacturer... Infineon Technologies AG Germany
[=]
[=] Application `AF F1` selected successfully
[=] Unknown AID and MasterFile can be selected. Maybe CIPURSE card in the perso state
```

### Datos extraidos - Ejemplo 2

| Campo | Valor |
| -------------- | ---------------------------------- |
| UID | `05 69 D1 A2 B1 03 E9` |
| ATQA | `00 44` |
| SAK | `20` [1] |
| Fabricante | Infineon Technologies AG Germany |
| ATS completa | `10 78 73 60 00 2A 26 A7 A1 14 80 41 00 88 A5 10` |
| Historical bytes | `2A26A7A11480410088A510` |
| Version CIPURSE| v2.2 |
| Perso state | filesystem |
| Profile | L |
| AID seleccionado | `AF F1` |

---

## Interpretacion de ATS

Ambas tarjetas comparten la misma estructura ATS (Answer to Select), lo que indica que son el mismo tipo de chip.

| Campo ATS | Valor | Significado |
| --------- | ----- | ----------- |
| TL | `10` | Longitud total: 16 bytes |
| T0 | `78` | TA1, TB1, TC1 presentes; FSCI = 8 (Frame Size = 256 bytes) |
| TA1 | `73` | Divisores soportados: DR [2,4], DS [2,4,8] |
| TB1 | `60` | SFGI = 0 (sin SFGT), FWI = 6 (FWT = 262144/fc) |
| TC1 | `00` | NAD no soportado, CID no soportado |

> [!info] Sobre FSCI y FWT
> - **FSCI = 8** significa que el Frame Size for Information (integrado a tarjeta) es de 256 bytes.
> - **FWI = 6** equivale a un Frame Waiting Time de 262144/fc (~4.8 ms a 13.56 MHz), el tiempo maximo que el lector espera por respuesta de la tarjeta.

### Comparacion de Historical Bytes

| Tarjeta | Historical Bytes | Diferencia |
| -------- | -------------------------- | ----------------------------- |
| Ejemplo 1 | `2A26A7A114804100AAB622` | Ultimos 4 bytes: `AAB622` |
| Ejemplo 2 | `2A26A7A11480410088A510` | Ultimos 4 bytes: `88A510` |

> [!tip] Observacion
> Los primeros 8 bytes de los Historical Bytes son identicos (`2A26A7A114804100`), confirmando que ambos chips comparten el mismo fabricante y revision. Los ultimos bytes diferencian instancias individuales.

---

## Estructura del Info File CIPURSE

El Info File es un archivo de 3 lineas (48 bytes) dentro del filesystem CIPURSE que contiene los metadatos de la tarjeta.

### Layout de bytes (basado en ambos ejemplos)

| Offset | Bytes (Ej1) | Bytes (Ej2) | Campo interpretado |
| ------ | ------------------------------------ | ------------------------------------ | ---------------------------- |
| 00.0-3 | `02 02 01 01` | `02 02 01 01` | Version: v2.2 (major=02, minor=02) |
| 00.4-7 | `00 00 00 00` | `00 00 00 00` | Flags/reservado |
| 00.8 | `05` | `05` | Longitud del UID o tipo |
| 00.9 | `03` | `03` | ??? |
| 00.10-15 | `69 61 BE 83 03 E9` | `69 D1 A2 B1 03 E9` | Parte del UID (sin byte de fabrica `05`) |
| 01.0-3 | `00 00 00 00` | `00 00 00 00` | Reservado |
| 01.4-5 | `20 84` | `22 01` | Datos de personalizacion |
| 01.6-7 | `5F 8A` | `00 4A` | Datos de personalizacion |
| 01.8-9 | `00 00` | `00 00` | Reservado |
| 01.10 | `82` | `82` | ??? |
| 01.11 | `2C` | `2C` | ??? |
| 01.12-13 | `1B FF` | `17 FF` | ??? |
| 01.14-15 | `DE 70` | `DF F9` | ??? |
| 02.0-3 | `00 00 01 01` | `00 00 01 01` | Flags de estado |
| 02.4 | `00` | `00` | ??? |
| 02.5-7 | `43 32 4C` | `43 32 4C` | ASCII: `C2L` (Profile L) |

> [!info] Perfil C2L
> El campo `C2L` al final del Info File corresponde al **Profile L** (Lite) de CIPURSE. Este perfil define el conjunto de funcionalidades soportadas por la tarjeta.

---

## Tarjetas CIPURSE en el Mundo Real

### Tarjetas identificadas

| Tarjeta                | Ubicacion | Tipo              | UID                    |
| ---------------------- | --------- | ----------------- | ---------------------- |
| T-mobilitat (papel)    | Barcelona | Papel/Temp        | `05 69 61 BE 83 03 E9` |
| T-mobilitat (variante) | -         | -                 | `05 69 D1 A2 B1 03 E9` |
| Tmoney                 | -         | Transporte public | -                      |

### Notas sobre tarjetas especificas

- **T-mobilitat (Barcelona):** Es una tarjeta de papel (ticket temporal) que utiliza CIPURSE. Es la primera deteccion documentada de este tipo en comunidad. Ambos ejemplares comparten fabricante (Infineon), version (v2.2), y perfil (L).
- **Tmoney:** Se ha confirmado en comunidad que Tmoney es una tarjeta de transporte publico CIPURSE. Snapper, en cambio, NO es CIPURSE.
- **Primera tarjeta CIPURSE detectada:** Reportada sin mas datos tecnicos en el log.

> [!warning] Snapper no es CIPURSE
> En la comunidad se aclara que, mientras Tmoney si es una tarjeta CIPURSE de transporte publico, Snapper no lo es. No confundir ambas tarjetas.

---

## Seguridad CIPURSE

### Estado actual del soporte en Proxmark3

En discusiones de comunidad sobre la seguridad de CIPURSE se ha senalado que apenas se ha investigado: el desarrollo del Proxmark3 ha priorizado otras areas, por lo que la seguridad de CIPURSE no ha sido analizada en profundidad internamente.

Tambien se ha observado que el nivel de seguridad real puede ser bueno o malo, al igual que con MIFARE: depende del proveedor y de su pericia en la implementacion.

**Estado:** observado en comunidad.

### Evaluacion de seguridad

| Aspecto | Detalle |
| --------------------- | -------------------------------------------------------------- |
| Soporte en PM3 | Basico: `hf ci info` funciona, pero no hay ataques dedicados |
| Estado de investigacion | Bajo: no se ha investigado la seguridad internamente |
| Comparacion con MIFARE | La seguridad depende del implementador, no solo del estandar |
| Especificaciones | Disponibles gratuitamente en el sitio de OSPT Alliance |
| Criptografia | Estandar abierto (a diferencia de MIFARE Classic) |

> [!tip] Especificaciones gratuitas
> Los datasheets y especificaciones de CIPURSE se pueden obtener gratuitamente desde la web de OSPT Alliance. Esto es una ventaja sobre estandares propietarios donde los documentos tecnicos estan bajo NDA.
> Ver: [[#Especificaciones y Recursos Oficiales]]

---

## Especificaciones y Recursos Oficiales

| Recurso | URL |
| ------------------- | --------------------------------------------- |
| OSPT Alliance - CIPURSE Specs | https://osptalliance.org/cipurse-specifications/ |

> [!info] CIPURSE Specifications
> Las especificaciones tecnicas completas de CIPURSE estan disponibles de forma gratuita en el sitio oficial de la OSPT Alliance. Esto incluye documentos sobre el perfil de seguridad, la estructura del filesystem, y los protocolos de comunicacion.

---

## Troubleshooting

### Mensajes de estado y su significado

| Mensaje | Significado | Accion sugerida |
| ------- | ----------- | --------------- |
| `MasterFile exist and can be selected` | La tarjeta responde correctamente al comando SELECT sobre el MasterFile. | Continuar con la lectura. |
| `Info file ( ok )` | El archivo de informacion interna fue leido correctamente. | Los datos CIPURSE son validos. |
| `Application 'AF F1' selected successfully` | Se selecciono la aplicacion con AID `AF F1`. | AID por defecto de CIPURSE. |
| `Unknown AID and MasterFile can be selected. Maybe CIPURSE card in the perso state` | El AID `AF F1` no es reconocido por la base de datos de PM3, pero el MasterFile es accesible. Esto sugiere que la tarjeta puede estar en estado de personalizacion (perso). | No es un error. La tarjeta probablemente ya esta personalizada pero PM3 no tiene el AID mapeado. Los datos se muestran correctamente de todas formas. |
| `[?] Hint: try hf mfu info` | Proxmark3 sugiere probar un comando alternativo para obtener mas datos. | Ejecutar `hf mfu info` para ver informacion complementaria de la capa ISO 14443. |

### Estado "perso state"

> [!warning] Mensaje frecuente: "Maybe CIPURSE card in the perso state"
> Este mensaje aparece en ambas lecturas reportadas. Indica que el AID `AF F1` no esta en la tabla de AIDs conocidos de Proxmark3. No significa necesariamente que la tarjeta este sin personalizar -- en estos casos, las tarjetas T-mobilitat de Barcelona ya estan operativas en el sistema de transporte. Es simplemente una limitacion de la base de datos de PM3 que no reconoce el AID especifico.

### Problemas y soluciones reportados

| Problema                                      | Solucion                                                                                                                              |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| AID `AF F1` no reconocido por PM3             | Ignorar el warning. La tarjeta funciona correctamente y los datos se leen bien. El mensaje es informativo, no un error real.          |
| Diferenciar Tmoney de Snapper                 | Verificar con `hf ci info`: si responde con estructura CIPURSE (MasterFile, Info file), es CIPURSE. Snapper no responde como CIPURSE. |
| Poca documentacion sobre seguridad de CIPURSE | Consultar las especificaciones oficiales gratuitas en https://osptalliance.org/cipurse-specifications/                                |

### Flujo de trabajo recomendado para analizar una tarjeta CIPURSE

1. Ejecutar `hf ci info` para obtener datos basicos (UID, ATS, Info File).
2. Si aparece el hint, ejecutar `hf mfu info` para datos complementarios.
3. Verificar el campo `Version` del Info File (ambos ejemplos: v2.2).
4. Verificar el campo `Profile` (ambos ejemplos: L / `C2L`).
5. Consultar las especificaciones OSPT para interpretar campos no documentados en PM3.

---

## Referencias Cruzadas

- [[Proxmark3]] - Herramienta principal para analisis RFID/NFC
- [[MIFARE]] - Estandar propietario comparable a CIPURSE
- [[ISO 14443]] - Estandar de capa fisica utilizado por CIPURSE
- [[Transit Cards]] - Categoria general de tarjetas de transporte
- [[T-mobilitat]] - Sistema de transporte de Barcelona que usa CIPURSE

---