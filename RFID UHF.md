---
title: "RFID UHF"
aliases:
 - "UHF"
 - "Ultra High Frequency RFID"
 - "EPC Gen2"
 - "RAIN RFID"
 - "ISO 18000-63"
 - "ISO 18000-6C"
tags:
 - UHF
 - EPC
 - Gen2
 - RFID
 - Proxmark3
date: 2026-06-08
---

# RFID UHF

> [!warning] Uso responsable
> Esta nota documenta investigación de seguridad, análisis técnico y modelos de amenaza sobre sistemas RFID/NFC/PACS. Úsala solo en laboratorio, hardware propio o entornos con autorización explícita. No debe aplicarse sobre sistemas ajenos, activos o en producción.

---

## Tabla de Contenidos

- [[#1. Fundamentos de UHF RFID]]
- [[#2. Arquitectura de Memoria UHF]]
- [[#3. Lectores y Hardware UHF]]
- [[#4. Tags UHF - Tipos y Formatos]]
- [[#5. Identificacion de Chips via TID]]
- [[#6. Clonacion y Duplicacion de Tags UHF]]
- [[#7. AWID UHF - Analisis y Criptoanalisis]]
- [[#8. HID UHF y SAMs]]
- [[#9. FlipperMeister - UHF para Flipper Zero]]
- [[#10. Ingenieria Inversa de Lectores UHF]]
- [[#11. Antenas y Diseno de PCBs para UHF]]
- [[#12. Etiquetas UHF en Aerolineas y Logistica]]
- [[#13. Etiquetas con LED - Kiloway]]
- [[#14. Emulacion UHF - Estado del Arte]]
- [[#15. Proxmark5 y UHF]]
- [[#16. Tags TID Changeable]]
- [[#17. UHF en Retail y Uniqlo]]
- [[#18. Sniffing con SDR en UHF]]
- [[#19. MrKeyFob y Servicios de Clonacion Comerciales]]
- [[#20. Recursos, Repositorios y Documentacion]]
- [[#21. Comandos y Protocolos de Lectores]]
- [[#22. Troubleshooting]]

---

## 1. Fundamentos de UHF RFID

La tecnologia UHF (Ultra High Frequency) RFID opera tipicamente en el rango de **860-960 MHz** y utiliza el protocolo **EPC Gen2** (tambien conocido como **ISO 18000-63** o **ISO 18000-6C**). A diferencia de LF y HF RFID, UHF utiliza **ondas electromagneticas** (acoplamiento por backscatter) en lugar de acoplamiento magnetico para alimentar los tags.

> [!info] Backscatter
> UHF RFID usa **backscatter modulado** para la comunicacion. El lector emite una onda portadora continua y el tag modula la reflexion de esa onda para transmitir datos. Esto implica comunicacion bidireccional: el tag debe escuchar, procesar y responder.
> Fuente: [Atlas RFID Store - Backscatter](https://www.atlasrfidstore.com/rfid-insider/explaining-backscatter-from-basic-to-advanced-principles/)

### 1.1 Por que UHF es dificil de clonar

1. **Hardware mas oscuro**: Menos personas experimentando con UHF = menos herramientas disponibles
2. **Chips con TID verdaderamente unico**: A diferencia de NFC donde se agotaron los UIDs, UHF permite numeros mucho mas grandes y no hay colisiones
3. **Comunicacion bidireccional**: Backscatter requiere escuchar, pensar y responder (no es solo broadcast)
4. **Datos derivados del TID**: El EPC generalmente se calcula en funcion del TID del chip, por lo que copiar datos entre chips no funciona directamente
5. **No existe hardware de emulacion comercial**: Solo papers academicos y PoCs

> [!tip] Estandar GS1
> Para aprender sobre UHF RFID, la mejor fuente es [GS1 RFID Standards](https://www.gs1.org/standards/rfid). El **Tag Data Standard (TDS)** en [ref.gs1.org/standards/#tds](https://ref.gs1.org/standards/#tds) describe como se codifican los datos.

### 1.2 Tecnologias Relacionadas

- **RAIN RFID**: Nombre comercial para UHF RFID basado en EPC Gen2
- **EPC Gen2**: Protocolo de interfaz aerea - [GS1 UHF Air Interface Protocol](https://www.gs1.org/standards/rfid/uhf-air-interface-protocol)
- **ISO 18000-63**: Estandar internacional equivalente a EPC Gen2
- **ISO 18000-64**: Variante con codificacion diferente en TID (menos comun)

---

## 2. Arquitectura de Memoria UHF

Los chips UHF pueden tener hasta **cuatro bancos de memoria**:

| Banco | Nombre | Descripcion | Escribible |
|-------|--------|-------------|------------|
| **EPC** | Electronic Product Code | Datos principales del tag, donde se almacena la credencial | Si (con o sin password) |
| **TID / XTID** | Tag Identification | Numero unico de fabrica, identifica modelo y fabricante del chip | **No** (excepto tags especiales "TID Changeable") |
| **USER** | User Memory | Memoria de proposito general | Si |
| **RFU / RESERVED** | Reserved | Contiene **Access Password** y **Kill Password** | Protegido |

> [!warning] Kill Password
> La **Kill Password** almacenada en RESERVED puede renderizar el tag permanentemente inutilizable si se ejecuta el comando KILL. Nunca experimentar con ella sin conocimiento exacto.

> [!info] Access Password
> Algunos sistemas (ej. AWID) usan el Access Password para verificar la autenticidad del tag. El lector puede requerir autenticacion antes de leer/escribir datos.

---

## 3. Lectores y Hardware UHF

### 3.1 Lectores Comunes

La siguiente lista fue compilada en la comunidad:

| Modelo | Notas |
|--------|-------|
| `LJYZN-105` | Base para muchos clones, protocolo conocido |
| `BY-RFID105` | Clon que reporta version v2.31, no soporta ISO18000-6B ni MonzaQT |
| `YRM100` / `YRM1001` | Modulo M5Stack UHF, usado en FlipperMeister, multiples variantes de antena |
| `MagicRF (Q)M100` | Variante del YRM |
| `ES-F3105U` | - |
| `UCM601` / `UCM606` | Base para varios lectores, usado en lectores de Mtoolstec |
| `YPD-R200` | Protocolo propio, SDK disponible en repo de klks |
| `FM-5XX` | - |
| `CF-RU5102` | Variante vendida por Piswords (posible clon) |
| `CF601` (Chafon) | Lector USB, ~18 dBm, alcance de ~2 teclados completos |
| `R800x` / `F206` | Lector economico con N32G43x y Si4463, reversible |
| `SR360` (Yanzeo) | Con PCB de antena adicional, HID interface |
| `R-801` | Posiblemente rebrand del Syc Reader, mismo SDK |
| `Laicard T5-AU` | Evaluado como deficiente, rango y potencia de escritura debiles |

> [!tip] PiSwords vende dos unidades UHF
> La blanca (original, firmware v1.23) y la negra (similar a MTools, usa Java). La blanca tenia problemas con la escritura del PC que la negra/MTools resolvio.

### 3.2 Versiones de Firmware

| Lector | Version Reportada | Notas |
|--------|-------------------|-------|
| PiSwords blanco (original) | `01.23` | Soporte basico |
| BY-RFID105 (clon) | `v2.31` | No soporta ISO18000-6B ni MonzaQT |
| F206 / R800x reversado | Firmware dumpeado | N32G43x, Si4463, bootloader + 1 app |

### 3.3 Lectores deescalados (~$15 USD)

Se encontro en Shopee/Taobao lectores UHF por menos de $15 USD con:
- Micro: **N32G43x** (pin-compatible con STM32F4)
- Transceptor: **Si4463**
- Sin proteccion de flash (firmware dumpeable via SWD)
- SDK y codigo de ejemplo incluidos

---

## 4. Tags UHF - Tipos y Formatos

### 4.1 Formatos Fisicos

| Formato | Descripcion | Uso Tipico |
|---------|-------------|------------|
| Inlays / Stickers | Pelicula con antena de aluminio, adhesivo | Control de acceso vehicular, inventario |
| Hard tags PVC | Tag rigido de PVC | Llaveros, control de acceso |
| Windshield tags | Tag para parabrisas con "Range Reduction Device" | Estacionamientos, accesos vehiculares |
| Laundry tags | Formato resistente a lavanderia | Seguimiento de textiles |
| Metal-compatible tags | Diseados para funcionar sobre superficies metalicas | Activos industriales |
| PCB tags | Chip UHF soldado en PCB con antena trazada | Prototipado, soluciones custom |
| SMD tags | Tamano minimo con antena integrada | Integracion en productos |
| Tire tags | Inlay de caucho para neumaticos | Seguimiento vehicular |
| Bowtie tags | Forma de pajarita, antena experimental | Prototipado |
| Race bib tags | Integrados en dorsales de carreras | Cronometraje deportivo |

### 4.2 Fabricacion de Tags Custom

Se demostro multiples metodos de fabricacion casera:

1. **Copper tape + plotter**: Cortar cinta de cobre de 0.05mm con un plotter de corte (ej. Silhouette), pegar sobre acrilico, soldar chip UHF. Basado en paper: [UHF RFID Antenna Tag Design](https://eprints.utm.my/85267/1/MohamadKamalARahim2019_UHFRFIDAntennaTagDesign.pdf)

2. **Pasta de plata conductiva (nano conductive silver paste)**: Usar para "frankensteinear" un tag danaado. Probado con Monza 4QT como donante y U8 como receptor.

3. **Laminadora**: Tag UHF en sticker + tarjeta impresa + laminar = tarjeta UHF custom tipo key card.

4. **Alambre AWG-26**: El F206 original usaba un simple alambre de 11.7cm como antena (aunque coax y u.FL son mejoras necesarias).

> [!info] Metodo de Strange Parts
> Scotty de Strange Parts y tecnicos de Impinj demostraron el metodo de prototipado con cinta de cobre cortada con plotter en un video. Tambien uso ACF (Anisotropic Conductive Film) para reparar tags UHF, aunque requiere un soldador especial custom.

---

## 5. Identificacion de Chips via TID

El **TID (Tag Identification)** es un numero unico de fabrica que permite identificar el fabricante y modelo del chip. Los primeros bytes del TID contienen informacion critica.

### 5.1 Estructura del TID

| Bytes TID | Significado |
|-----------|-------------|
| `E2 80 xx yy` | Identificador de fabricante y modelo |
| Bytes siguientes | Serial unico del tag |

### 5.2 Chips Identificados por TID

| TID Prefix | Chip | Fabricante | Notas |
|------------|------|------------|-------|
| `E280 1190` | M750 | Impinj | Usado en tags AWID |
| `E280 3412` | H3 | Alien Technology | Basico, OTP en EPC |
| `E280 3821 20 00 6x` | H9 | Alien Technology | MDID 003/821 |
| `E200 3412` | H3 | Alien Technology | Serializado, formato SOT-23 disponible |
| `E280 68xx` / `E2 80 68` | UCODE 9 | NXP | Kill Password en RESERVED locked en retail |
| `E2 80 xx` (EP Micro) | Desconocido | EP Microelectronics | Usado en tags TID Changeable |

> [!tip] Herramienta de identificacion
> **Digits** creo una herramienta para identificar chips a partir del TID, disponible en: [UHF Tag and IC Database](https://github.com/Didgitalpunk/UHF-tag-and-IC-database)
> Ademas, Digits publico una guia para determinar el tipo de IC: `determining_IC_type.docx`.

### 5.3 Chips Especificos y sus Capacidades

| Chip | EPC Words | USER Words | TID Words | Notas Especiales |
|------|-----------|------------|-----------|------------------|
| Alien H3 (Higgs 3) | Variable | Variable | - | OTP bits en EPC, disponible en formato SOT-23 |
| Alien H9 (Higgs 9) | 8 | 43 | 20 | Reemplazo moderno del H3 |
| Impinj M750 | - | - | - | Usado en tags AWID |
| Impinj Monza 4QT | - | - | - | Privacy mode, usado en HID U90 |
| Impinj Monza R6-P | - | - | - | Mencionado en contexto AWID (posiblemente incorrecto) |
| NXP UCODE 9 | - | - | - | Kill password locked en retail (Uniqlo) |
| EM4325 | - | - | - | Soporta formatos TID no-EPC (requiere produccion custom) |
| U8 | - | - | - | Usado como donante para reparaciones |

---

## 6. Clonacion y Duplicacion de Tags UHF

> [!warning] Uso responsable
> Analisis de seguridad. Solo sobre hardware/credenciales propios o con autorizacion; sobre sistemas ajenos es ilegal.

> [!abstract] Enfoque defensivo
> Esta seccion documenta **por que la clonacion UHF es (y no es) una debilidad** de sistemas de control de acceso como AWID. El interes es entender la robustez del esquema: que evita la copia (TID inmutable, vinculo EPC-TID, Access Password) y donde el esquema sigue dependiendo de seguridad por oscuridad. Se conserva el analisis tecnico para evaluar el riesgo, no como receta de duplicacion.

### 6.1 El Problema Fundamental

La clonacion UHF es significativamente mas compleja que LF/HF porque:

1. **El TID es inmutable** (en tags normales): No se puede copiar a otro chip
2. **El EPC esta vinculado al TID**: El EPC se calcula usando el TID como factor
3. **Access Password**: Puede usarse para verificar autenticidad del tag
4. **Kill Password**: Puede estar configurada y_locked

> [!warning] Copiar solo el EPC no funciona
> Multiples usuarios confirmaron que simplemente copiar el EPC a un nuevo tag no funciona para sistemas como AWID. El EPC debe ser calculado correctamente para el TID del chip destino.

### 6.2 Metodos de Clonacion Conocidos

| Metodo | Descripcion | Dificultad |
|--------|-------------|------------|
| **TID Changeable tags** | Usar tags especiales con TID modificable para copiar TID+EPC completo | Media - requiere tags especificos |
| **Calculo de EPC** | Calcular el EPC correcto para el nuevo TID usando el algoritmo del sistema | Alta - requiere ingenieria inversa del algoritmo |
| **SDR sniffing** | Capturar comunicacion lector-tag para extraer passwords y algoritmos | Alta - requiere SDR y conocimientos de RF |
| **Servicios comerciales** | MrKeyFob y otros pueden clonar tags con solo FC/CN impresos | Baja - pero costoso (~$50 USD por tag) |

### 6.3 Funcion Matematica de Clonacion

Segun el analisis recopilado, la funcion teorica es:

```
f(TID, CN, FC, format) = EPC correcto
```

Donde:
- **TID**: Tag IDentification (unico, inmutable en tags normales)
- **CN**: Card Number (numero impreso en el tag)
- **FC**: Facility Code (codigo de instalacion)
- **format**: Formato de codificacion (ej. AWID 26-bit, Wiegand 34)

> [!info] Ejemplo AWID 26-bit UHF (analisis de la debilidad)
> Estructura de un tag de control de acceso AWID, usada aqui para analizar **que tan vinculado esta el EPC al TID** y por que copiarlo no basta. Los valores concretos atados a una instalacion real (TID/EPC/FC/CN) se han redactado; lo relevante es la relacion entre campos, no los datos:
> - TID: `E2801190<TID_REDACTADO>` (prefijo de chip Impinj M750)
> - EPC: `<EPC_REDACTADO>`
> - FC: `<FC_REDACTADO>`, CN: `<CN_REDACTADO>`, Formato: AWID 26-Bit UHF
> - Chip identificado como Impinj M750 (prefijo `E2801190`)
>
> La leccion defensiva: la dependencia `EPC = f(TID, ...)` significa que el esquema **no** se rompe copiando bytes; su resistencia (o fragilidad) reside en el secreto del algoritmo y en la verificacion del Access Password por el lector.

---

## 7. AWID UHF - Analisis y Criptoanalisis

AWID es un sistema de control de acceso que utiliza tags UHF con codificacion propietaria. Fue uno de los temas mas discutidos.

### 7.1 Estado del Conocimiento

| Aspecto | Estado |
|---------|--------|
| Algoritmo de codificacion EPC | **Desconocido** por la comunidad publica |
| Access Password | Posiblemente verificada por el lector antes de aceptar el tag |
| TID requirement | No se necesitan tags TID Changeable |
| Chip requerido | Mismo chip que el original (M750 para AWID) |
| Servicios que pueden clonar | MrKeyFob, otros servicios online |
| Metodo de MrKeyFob | SDR + ingenieria inversa del protocolo |

### 7.2 Intentos de la Comunidad

- En la comunidad se afirmo poder calcular EPCs AWID con solo TID, FC, CN y formato, pero **el metodo no se compartio**
- Se han recopilado dumps anonimos para intentar ingenieria inversa del algoritmo
- Miembros de la comunidad aportaron datos de tags AWID para el dataset
- En un caso practico se intento clonar con TID Changeable sin exito; el lector no responde a tags copiados

### 7.3 Hipotesis sobre el Algoritmo

1. El lector AWID podria verificar el **Access Password** antes de aceptar el tag
2. El **EPC** es calculado usando: `f(TID, FC, CN, format)`
3. MrKeyFob podria almacenar el algoritmo **server-side** y solo necesita FC/CN del cliente
4. Posiblemente existe un **checksum** o verificacion en el EPC
5. El algoritmo podria derivarse del **TID** para generar un Access Password especifico

> [!warning] Seguridad mediante oscuridad
> En la comunidad se ha expresado frustracion por la falta de transparencia respecto a los metodos de codificacion AWID: una parte de la comunidad busca avanzar el conocimiento compartido, pero no toda, predominando en algunos casos una postura de seguridad por oscuridad.

---

## 8. HID UHF y SAMs

### 8.1 HID U90

El **HID U90** es un lector/credential UHF de HID Global que combina UHF con SIO (Secure Identity Object).

| Aspecto | Detalle |
|---------|---------|
| Precio original | Muy alto |
| Precio de segunda mano | ~$100 USD en eBay |
| Interior | Antena con rattle reportado, no se ha abierto publicamente |
| SAM (U90) | SAM especifica para UHF, configurada diferente a SAMs normales |
| Disponibilidad | "Unobtainium" - muy dificil de conseguir |

### 8.2 FlipperMeister y HID UHF

| Componente | Estado |
|------------|--------|
| SAMs normales (no-UHF) | Disponibles, extraidas de lectores no-UHF |
| SAM U90 | Muy caras, requieren lector U90 completo |
| Seader (FAP) | Planeado soporte UHF via SAM + modulo UHF |
| Protocolo | SAM obtiene privacy key del lector, lee SIO, verifica como credential SE normal |
| Chips soportados | Monza 4QT (privacy mode) y posiblemente Alien H3 |

### 8.3 ICE1803 Elite UHF

En la comunidad se reporto poder generar tags ICE1803 Elite UHF disponiendo de las llaves. El proceso implica:
- Tags Monza 4QT con privacy password
- Password podria ser "zero keyed"
- Se podrian hacer zero key UHF SAMs para las placas de Digits

### 8.4 SAMs y FlipperMeister

| Tipo SAM | Puerto UART | Notas |
|----------|-------------|-------|
| SAM normal (lectura HF) | UART 15/16 | Funciona con Seader |
| SAM UHF (futuro) | UART separado | Planeado para soporte completo UHF HID |

> [!tip] Programacion de SAMs en FlipperMeister
> Se descubrio que se puede usar la app **GPIO en modo passthrough** del Flipper para hablar directamente con el SEC1210:
> - **T=0**: Funciona bien
> - **T=1**: Necesita mas trabajo
> - SAM va orientado hacia el puerto USB

---

## 9. FlipperMeister - UHF para Flipper Zero

El **FlipperMeister** es una placa disenada por **Digits** que permite anadir capacidades UHF y SAM al Flipper Zero.

### 9.1 Versiones

| Version | Cambios |
|---------|---------|
| V1 | Primer diseno, case disponible |
| V2.6.0 | Wiring del conector picoblade corregido para UHF, ahora usa cable Molex P/N: `151340500` directamente |
| V2 (con case grande) | Case para antenas YRM grandes, soporta todas excepto las 2 mas pequenas |

### 9.2 Caracteristicas

- Modulo UHF: YRM1001 (M5Stack UHF Reader)
- Socket SAM: Formato SIM o chip para soldar
- **Dual socket/chip**: Permite tener SAM normal + SAM U90 simultaneamente
- Puertos UART separados para UHF y SAM (pueden usarse simultaneamente)
- Switch **Auto/Force-On**: Conecta GPIO al pin EN del modulo YRM
 - Pin 7 (C3) para control externo
 - 5V y 3.3V compatibles
 - Algunos YRM100 tienen EN cortocircuitado a VCC (requiere corte de traza y bodge wire)

> [!warning] YRM100 Enable cortocircuitado
> En algunos modulos YRM100, el pin Enable esta cortocircuitado a VCC internamente, impidiendo control externo. Solucion: cortar la traza y hacer un bodge wire. Requiere estacion de aire caliente para levantar el modulo de la placa de antena.

### 9.3 Antenas YRM100

El YRM100 viene en diferentes tamanos de antena:

| Tipo | Rango | Consumo |
|------|-------|---------|
| Antena pequena | ~10cm | Bajo |
| Antena mediana | ~50cm | Medio |
| Antena grande | ~1-2m | Alto (verificar consumo vs Flipper) |

> [!info] Antena off-board
> Se diseno un case grande que monta la placa FlipperMeister por un lado y la antena YRM por el otro, con agujeros de montaje para todas las antenas excepto las dos mas pequenas.

### 9.4 Vendedor

**Red Team Tools** vende el FlipperMeister con opciones:
- Placa sola
- Con modulo YRM1001
- Con SAM HID soldada

---

## 10. Ingenieria Inversa de Lectores UHF

### 10.1 Lector F206 / R800x - Caso de Estudio

En la comunidad se documento la ingenieria inversa completa de un lector UHF economico:

| Paso | Descripcion |
|------|-------------|
| 1. Identificacion | Comprado en Shopee por ~$15, protocolo inicia con "RF" |
| 2. Apertura visual | Micro N32G43x con SWD breakout, Si4463 como transceptor |
| 3. Dump de firmware | Sin proteccion de flash, dump exitoso via JLink/SWD |
| 4. Recuperacion | 70% del firmware recuperado usando SDK original como referencia |
| 5. Reversado de PCB | Componentes con numeros lijados, recuperados parcialmente con laser |
| 6. Remake de PCB | Recreado con componentes 0805, schematic publicado |
| 7. Verificacion | PCB reversada funcional tras 2 dias de debugging |



### 10.2 Componentes Clave del F206

| Componente | Funcion |
|------------|---------|
| **N32G43x** | Microcontrolador principal (ARM Cortex-M4, pin-compatible STM32F4) |
| **Si4463** | Transceptor RF sub-GHz |
| **D1, D2** | Diodos para demodulacion I/Q (espaciados ~28mm, sin relacion con longitud de onda) |
| **CH9329** | Conversor serial a USB (en algunas variantes) |
| **Antena** | Alambre AWG-26 de 11.7cm (en version original) |

### 10.3 PCB Rediseado por Digits

Digits rediseo el schematic para formato Proxmark con mejoras:
- Componentes 0402 (con 0805 para capacitores tank y LEDs)
- Placa de 4 capas
- Modulo Bluetooth integrado
- Formato tarjeta de credito
- Conector SSMB/SMB para antenas intercambiables (push-pull)

### 10.4 Herramientas de Reversado

| Herramienta | Uso |
|-------------|-----|
| **JLink** | Debugging via SWD |
| **Osciloscopio** | Verificar senales RF y debug de circuitos |
| **Frida** | Sniffing de comunicacion USB (tap `hidWriteData`/`hidReadData`) |
| **Claude AI** | klks uso Claude para traducir ASM decompilado a codigo compilable |

### 10.5 Firmware y Schematics Publicados

klks publico en su repositorio:
- Firmware dumpeado
- Notas del reversado
- Schematics del PCB
- Datasheets de componentes

---

## 11. Antenas y Diseno de PCBs para UHF

### 11.1 Tipos de Antena

| Tipo | Descripcion | Rendimiento |
|------|-------------|-------------|
| Wire (AWG-26, 11.7cm) | Alambre simple | Basico pero funcional |
| PCB trace antenna | Trazas en PCB | Mejor, depende del diseno |
| Copper tape + plotter | Cinta de cobre cortada con plotter | Buen prototipado |
| Bowtie | Forma de pajarita | Experimental |
| Ceramic patch | Antena ceramica | Buena direccionabilidad |
| Meander line | Trazas serpenteadas | Compacta para espacios reducidos |

### 11.2 Diseno de Antena PCB

Digits esta trabajando en una antena PCB para formato tarjeta de credito:

- **Frecuencia**: 900 MHz (longitud de onda ~33cm)
- **Diseno**: Board-edge compatible
- **Referencia**: Paper de Wiley - [Antenna Design for UHF RFID](https://onlinelibrary.wiley.com/doi/epdf/10.1155/2021/9965252)
- **Objetivo**: Integrar LED indicador de campo UHF (detector trifrecuencia LF/HF/UHF)

> [!info] Detector de campo trifrecuencia
> Digits planea un detector de campo RFID en formato tarjeta que funcione en LF, HF y UHF. Lab401/RRG ya lanzo un producto similar, lo que inicialmente desmotivo a Digits.

### 11.3 Consideraciones de Diseno

| Aspecto | Detalle |
|---------|---------|
| Ancho de traza RF | Debe recalcularse si cambia el numero de capas o substrato |
| Longitud de onda 900 MHz | ~33cm |
| Espaciado D1-D2 | ~28mm (no critico, usado para I/Q) |
| Capas PCB | 4 capas recomendado, 6 capas muy costoso |
| Componentes | 0402 para produccion, 0805 para prototipado/debug |
| ESD protection | USBLC6-2SC6 recomendado para lineas USB D+/D- |

### 11.4 Conectores RF

Digits selecciono conectores **SSMB** (push-pull) para antenas intercambiables:
- Push-pull en lugar de roscado (como SMA)
- Compacto
- Variante SMB tambien viable dependiendo del espacio

---

## 12. Etiquetas UHF en Aerolineas y Logistica

### 12.1 Aerolineas con UHF en Equipaje

| Aerolinea | Estado | Notas |
|-----------|--------|-------|
| **Delta** | Sistema completo | ~$50M invertidos, 344 estaciones, tags RAIN RFID, 10m alcance, 99.9% precision |
| **Alaska Airlines** | Hubs principales | SEA, PDX, SFO, LAX, ANC |
| **Qantas** | Descontinuado | Q Bag Tags (UHF) ya no se venden pero los existentes funcionan |
| **Allegiant** | Parcial | Tags impresos en Las Vegas |
| **Air Canada** | Parcial | Solo en vuelos internacionales desde ciertos aeropuertos |
| **American** | Posible prueba | Datos no concluyentes |

> [!info] Solo tags permanentes
> Los tags de papel dispensados en kioskos generalmente no son UHF. Los tags UHF son los permanentes (ej. Q Bag Tags de Qantas, tags tipo tarjeta de Delta).

### 12.2 Salto Systems (Windshield Tags)

**Salto** y **Deister Electronics** fabrican tags UHF para parabrisas con tecnologia dual (UHF + MFC 4K / DESFire EV3). El sistema Salto Long Distance XS Reader:
- Usa solo ID (sin autenticacion)
- Considerado **poco fiable** por integradores
- Seguridad muy debil: en la comunidad se ha descrito como trivial de robar o emular. **Estado:** observado en comunidad.

### 12.3 Uniqlo - Retail UHF

Se han encontrado tags UHF en Uniqlo:
- **NXP UCODE 9** (TID: `006 915`)
- **Impinj M750** (TID: `001 190`)
- **Kill Password** en RESERVED esta **locked**

---

## 13. Etiquetas con LED - Kiloway

### 13.1 Funcionamiento

Los tags **Kiloway** con LED se iluminan con un simple comando de **lectura**:

> [!tip] LED con solo un READ
> Contrario a lo esperado, no se necesita un bit especial ni alimentacion continua. Un comando de lectura estandar enciende el LED del tag Kiloway.
> Fuente: klks' [UHF RFID Notes - Tags Antenna](https://github.com/klks/UHF_RFID_Notes/blob/main/TAGS-ANTENNA.md#kiloway)

### 13.2 Documentacion de Referencia

- Repo de klks: [UHF_RFID_Notes - Kiloway](https://github.com/klks/UHF_RFID_Notes/blob/main/TAGS-ANTENNA.md#kiloway)
- Voyantic Application Note: [Testing a Tag with Kiloway LED IC](https://voyantic.com/wp-content/uploads/2022/09/application-note-testing-a-tag-with-kiloway-led-ic.pdf)
- Los tags Kiloway tienen **OTP bits en el EPC**

---

## 14. Emulacion UHF - Estado del Arte

### 14.1 Por que no existe emulacion comercial

1. **Backscatter bidireccional**: El tag debe escuchar, procesar y responder en tiempo real
2. **Modulacion compleja**: La modulacion usada para TX/RX es tricky
3. **Timing**: Las respuestas deben ser en ventana temporal precisa
4. **Hardware**: No existe un producto comercial que lo haga

### 14.2 Proyectos Academicos y PoCs

| Proyecto | URL | Descripcion |
|----------|-----|-------------|
| SDR UHF RFID Tag | [github.com/nicolas-barbot/SDR_UHF_RFID_tag](https://github.com/nicolas-barbot/SDR_UHF_RFID_tag) | Implementacion SDR de tag UHF |
| zUHF RFID | [github.com/zaphoxx/zuhf-rfid](https://github.com/zaphoxx/zuhf-rfid) | Emulacion con CC1101, alcance limitado |
| zaphoxx-uhf-rfid (v2) | [github.com/zaphoxx/zaphoxx-ufh-rfid](https://github.com/zaphoxx/zaphoxx-uhf-rfid) | Version mas reciente, solo codigo |
| Simple Open-Source UHF RFID Tag Platform | Paper PDF compartido | Paper academico con PoC |
| nicolas-barbot repos | [github.com/nicolas-barbot](https://github.com/nicolas-barbot) | Implementaciones SDR de tag y lector |

### 14.3 Enfoques Propuestos

| Enfoque | Viabilidad | Complejidad |
|---------|-----------|-------------|
| HackRF | Dificil por la bidireccionalidad | Alta |
| Dos CC1101 (TX + RX) | Posible pero nadie lo ha implementado | Media-Alta |
| GNU Radio pipeline | Teoricamente posible | Alta |
| RF switch + antena separada | Propuesta para futuro PCB custom | Media |
| 4-way RF switch | Propuesta de klks: un par para R/W, otro para emulacion | Media |

### 14.4 Futuro PCB Custom (Digits + klks)

Plan a largo plazo para crear un lector/escritor/emulador UHF custom:
1. **Fase 1**: Miniaturizar el diseno F206 reversado
2. **Fase 2**: Reemplazar MCU N32G43x por STM32F4, ESP32 (con WiFi/BT) o RP2350
3. **Fase 3**: Implementar emulacion via RF switch o antena separada
4. PCB enviada a fabrica desde la comunidad, resultados esperados en ~2 semanas

---

## 15. Proxmark5 y UHF

### 15.1 Estado

- Proxmark5 tendra soporte UHF via **modulo de extension**
- El modulo sera similar al YRM100 (modulo externo)
- **No** se espera emulacion, sniffing ni funciones avanzadas - solo lectura/escritura


> [!warning] Expectativas realistas
> Segun lo comentado en la comunidad, aparentemente seria solo un modulo similar al YRM. No hay certeza, pero de ser asi no incluiria emulacion, sniffing ni funciones avanzadas. **Estado:** observado en comunidad / pendiente de validar.

---

## 16. Tags TID Changeable

### 16.1 Que son

Tags UHF especiales donde el **TID (normalmente inmutable)** puede ser modificado. Son "magic tags" equivalentes para UHF.

### 16.2 Disponibilidad

| Vendedor              | Formato                | Material                | Chip                                |
| --------------------- | ---------------------- | ----------------------- | ----------------------------------- |
| PiSwords (AliExpress) | Sticker/inlay          | Aluminio sobre pelicula | Mismo chip que otros TID Changeable |
| Vendedor              | Hard tag PVC           | PVC rigido              | Mismo chip, nueva forma             |
| Vendedor              | Nuevo formato circular | -                       | Mismo chip                          |

> [!info] Limitaciones de TID Changeable
> - **Rango terrible** comparado con tags normales
> - Mismo chip subyacente que los TID Changeable normales (mismas limitaciones)
> - El chip es de **EP Microelectronics** segun el TID

### 16.3 Uso para Clonacion

Para clonar un tag UHF, el flujo teorico con TID Changeable es:
1. Obtener TID y EPC del tag original
2. Escribir el TID original en el tag TID Changeable
3. Escribir el EPC correcto para ese TID
4. Verificar que el sistema acepta el tag

> [!warning] Rango reducido
> Los tags TID Changeable tienen rendimiento de antena significativamente peor. Acercar el tag al lector durante las pruebas.

---

## 17. UHF en Retail y Uniqlo



| Propiedad | Valor |
|-----------|-------|
| Chip 1 | NXP UCODE 9 (TID `006 915`) |
| Chip 2 | Impinj M750 (TID `001 190`) |
| Kill Password | Locked en RESERVED |
| Proposito | Control de inventario / anti-robo |

---

## 18. Sniffing con SDR en UHF

### 18.1 Concepto

A diferencia de HF (acoplamiento magnetico), UHF usa ondas de radio reales, lo que permite **esnifar la comunicacion a distancia** con un SDR (Software Defined Radio).

### 18.2 Aplicaciones

| Uso | Descripcion |
|-----|-------------|
| Extraer Access Password | Capturar el password enviado por el lector durante autenticacion |
| Analizar protocolo | Ver exactamente que comandos envia el lector |
| Reverse engineering | Entender como el lector codifica/verifica los tags |
| Ver MrKeyFob | Segun observaciones de comunidad, MKF uso SDR para reversear sus tags |


---

## 19. MrKeyFob y Servicios de Clonacion Comerciales

> [!note] Contexto descriptivo
> Se documentan estos servicios como **fenomeno del ecosistema** (existen, cobran, usan SDR + RE y atan su software a un lector concreto) para entender el panorama de amenazas frente a AWID/UHF. No es una via recomendada ni una guia para contratarlos; el detalle del backend y la verificacion server-side ilustra **por que el esquema sigue apoyandose en oscuridad**.

### 19.1 Como Funciona MrKeyFob

| Aspecto | Detalle |
|---------|---------|
| Input requerido | Solo **FC** y **CN** impresos en el tag |
| No necesita tag fisico | El cliente envia solo los numeros impresos |
| Output | Tag nuevo codificado que funciona sin enrollamiento |
| Software | Verifica TID del lector contra servidor |
| Backend | Servicio backend en la nube de un tercero (verificacion de creditos y TID) |
| Verificacion | Verifica creditos, TID del lector vs orden |
| Precio | ~$50 USD por tag UHF (markup ~50x sobre chip Alien H9 generico) |
| Metodo de RE | SDR para reversear protocolos (observado en comunidad) |

### 19.2 Seguridad del Software MKF

En la comunidad se analizo el software de MKF:
- Verifica el **TID del lector** contra su servidor para asegurar que sea el lector asociado a la compra
- Si detecta un lector no asociado: "unsupported tag"
- Toda la logica de codificacion esta **server-side**
- El software se conecta al backend para verificar multiples condiciones

### 19.3 SumoKey

- **Vinculado** a MrKeyFob (mismo ecosistema)
- Software bloqueado: no funciona si detecta un R/W no asociado a la orden
- Usa tags Alien H9 (mismos que se pueden comprar genericos por ~$1)



---

## 20. Recursos, Repositorios y Documentacion

### 20.1 Repositorios Principales

| Repositorio | Autor | URL | Contenido |
|-------------|-------|-----|-----------|
| UHF RFID Notes | klks | [github.com/klks/UHF_RFID_Notes](https://github.com/klks/UHF_RFID_Notes) | SDKs, notas de tags, lectores, papers, links |
| UHF Tag and IC Database | Digits | [github.com/Didgitalpunk/UHF-tag-and-IC-database](https://github.com/Didgitalpunk/UHF-tag-and-IC-database) | Herramienta para identificar chips via TID |
| SDR UHF RFID Tag | nicolas-barbot | [github.com/nicolas-barbot/SDR_UHF_RFID_tag](https://github.com/nicolas-barbot/SDR_UHF_RFID_tag) | Implementacion SDR de tag |
| zUHF RFID | zaphoxx | [github.com/zaphoxx/zuhf-rfid](https://github.com/zaphoxx/zuhf-rfid) | Emulacion UHF con CC1101 |

> [!info] Repositorio de klks - PINNED
>Contiene:
> - SDKs para multiples lectores (LJYZN-105, YPD-R200, CF601, etc.)
> - Documentacion de tags y antenas
> - Links a papers academicos
> - Datasheets

### 20.2 Estandares y Normativas

| Documento | URL | Descripcion |
|-----------|-----|-------------|
| GS1 RFID Standards | [gs1.org/standards/rfid](https://www.gs1.org/standards/rfid) | Estandar oficial EPC Gen2 |
| Tag Data Standard (TDS) | [ref.gs1.org/standards/#tds](https://ref.gs1.org/standards/#tds) | Como se codifican los datos |
| UHF Air Interface Protocol | [gs1.org/standards/rfid/uhf-air-interface-protocol](https://www.gs1.org/standards/rfid/uhf-air-interface-protocol) | Protocolo de interfaz aerea |
| ISO 18000-63 | - | Estandar internacional equivalente |

### 20.3 Papers Academicos

| Paper | URL / Referencia | Tema |
|-------|------------------|------|
| Simple Open-Source UHF RFID Tag Platform | PDF compartido en la comunidad | Plataforma tag UHF open-source |
| UHF RFID Antenna Tag Design | [eprints.utm.my/85267](https://eprints.utm.my/85267/1/MohamadKamalARahim2019_UHFRFIDAntennaTagDesign.pdf) | Diseno de antenas con cinta de cobre |
| Antenna Design (Wiley) | [onlinelibrary.wiley.com/doi/epdf/10.1155/2021/9965252](https://onlinelibrary.wiley.com/doi/epdf/10.1155/2021/9965252) | Diseno de antenas UHF RFID |
| Voyantic - Kiloway LED | [voyantic.com](https://voyantic.com/wp-content/uploads/2022/09/application-note-testing-a-tag-with-kiloway-led-ic.pdf) | Testing tags con Kiloway LED IC |
| Politecnico di Milano | [politesi.polimi.it/handle/10589/241018](https://www.politesi.polimi.it/handle/10589/241018) | Paper no accesible, solicitado por klks |
| IEEE Xplore UHF RFID | [ieeexplore.ieee.org](https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=UHF%20RFID) | Papers academicos (paywalled) |

### 20.4 Videos y Tutoriales

| Recurso | URL | Tema |
|---------|-----|------|
| Derek Jamison (Flipper coding) | [youtube.com/@MrDerekJamison](https://www.youtube.com/@MrDerekJamison) | Tutoriales de programacion para Flipper |
| Strange Parts | YouTube | Scotty reparando tags UHF con ACF, entrevista con Impinj |

### 20.5 Herramientas de Software

| Herramienta | Uso | Notas |
|-------------|-----|-------|
| ZK_RFID105_demo | Software para PiSwords blanco | Funciones basicas |
| YPD SDK | Software para YPD-R200 | En repo de klks |
| Frida | Interceptacion de llamadas USB/HID | Para reversear software de lectores |
| YRM100 software (Avalonia) | Remake cross-platform por Mistial Dev | Pendiente de publicar |
| GUI de klks (C#) | UI unificada para multiples lectores | En desarrollo |

---

## 21. Comandos y Protocolos de Lectores

### 21.1 Protocolo LJYZN-105

| Comando | Codigo | Descripcion |
|---------|--------|-------------|
| Inventory | `0x01` | Escaneo continuo de tags en rango |
| Inventory Single | `0x0f` | Escaneo unico |
| Set Region | - | Cambiar banda de frecuencia (AFIA, CN, etc.) |
| Set Power (dBm) | - | Ajustar potencia de salida (max 30 dBm) |
| Set Inventory Interval | - | Intervalo de sondeo (min ~50ms para desktop readers) |

### 21.2 Comandos Genericos EPC Gen2

| Operacion | Comando EPC Gen2 | Notas |
|-----------|-------------------|-------|
| Read EPC | `READ` (banco 01) | Datos del Electronic Product Code |
| Read TID | `READ` (banco 10) | Tag Identification, solo lectura |
| Read USER | `READ` (banco 11) | Memoria de usuario |
| Read RESERVED | `READ` (banco 00) | Access Password + Kill Password |
| Write EPC | `WRITE` (banco 01) | Requiere cuidado con overflow de memoria |
| Write USER | `WRITE` (banco 11) | Memoria de usuario escribible |
| Lock | `LOCK` | Bloquear bancos de memoria |
| Kill | `KILL` | Desactivar permanentemente el tag |
| Access | `ACCESS` | Autenticarse con Access Password |

### 21.3 Proxmark3 - Comandos HF15 (ISO 15693 / UHF)

> [!info] Proxmark3 y UHF
> El Proxmark3 tiene soporte limitado para ISO 15693 via comandos `hf 15`, pero **no** soporta EPC Gen2 UHF directamente. Para UHF Gen2 se requieren lectores dedicados.

### 21.4 Lectura con YPD-R200

Ejemplo de lectura de tag con software YPD:

| Campo | Valor de Ejemplo |
|-------|------------------|
| TID | `E2 80 38 21 20 00 68 21 04 32 41 DC 01 0D 34 15` |
| Chip identificado | Alien H9 (MDID 003/821) |
| EPC Words | 8 |
| USER Words | 43 |
| TID Words | 20 |

---

## 22. Troubleshooting

### 22.1 Problemas con Lectores

| Problema                                  | Solucion                                                                                                                           |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Lector UHF no responde por serial         | Verificar TX/RX cruzados; probar USB directo; abrir gabinete para identificar modulo                                               |
| Lector beeps pero no hay respuesta serial | El lector funciona pero el protocolo serial es desconocido; abrir para ver PCB y buscar chip                                       |
| Lectura poco fiable corriendo             | Usar tags mas grandes; aumentar dBm a 30; reducir intervalo de inventario; experimentar con banda de frecuencia; salir al exterior |
| Error "memory overrun" al escribir EPC    | Los datos exceden el espacio del banco EPC del chip; verificar capacidad del chip                                                  |
| Lector custom sin documentacion           | Abrir gabinete, identificar chip/UART, buscar SDK en repo de klks, contactar vendedor                                              |
| Region incorrecta afecta rendimiento      | Usar comando Set Region para ajustar banda; ensanchar la banda mejora frequency hopping                                            |
| Software MKF dice "unsupported tag"       | El TID del lector no esta asociado a la orden; MKF verifica TID contra servidor                                                    |

### 22.2 Problemas con Tags

| Problema                                    | Solucion                                                                               |
| ------------------------------------------- | -------------------------------------------------------------------------------------- |
| Tag TID Changeable no lee bien              | Acercar al lector; rango significativamente peor que tags normales                     |
| Copiar EPC a nuevo tag no funciona          | El EPC debe calcularse para el TID del nuevo chip; no se puede copiar directamente     |
| Tag AWID copiado no aceptado                | El sistema puede verificar Access Password; el EPC debe calcularse para el TID destino |
| RESERVED bloqueado, no se puede reprogramar | El fabricante bloqueo el banco RESERVED; no se puede cambiar Access/Kill password      |
| Tag danao (antena rota)                     | Frankensteinear con pasta de plata conductiva o ACF; conectar chip a antena de donante |

### 22.3 Problemas con FlipperMeister

| Problema                                 | Solucion                                                                        |
| ---------------------------------------- | ------------------------------------------------------------------------------- |
| Modulo YRM no enciende con switch Auto   | Algunos YRM100 tienen EN cortocircuitado a VCC; cortar traza y hacer bodge wire |
| Dificultad ver silkscreen de orientacion | SAM va hacia el puerto USB; verificar texto en parte inferior de la placa       |
| Cable picoblade incompatible             | V2.6.0 corrigio el wiring; usar cable Molex P/N `151340500`                     |

### 22.4 Problemas con Antenas

| Problema                                  | Solucion                                                                    |
| ----------------------------------------- | --------------------------------------------------------------------------- |
| Rango insuficiente con lector desktop     | Aumentar dBm; usar tags mas grandes; ajustar region; salir de interiores    |
| Tag casero de cobre pierde rango          | Aun funcional con perdida moderada; optimizar diseno de antena              |
| Lectores economicos con antena de alambre | Reemplazar con coax + u.FL; usar conector SSMB para antenas intercambiables |

---

## Crosslinks

- [[DESFire]] - Mifare DESFire, mencionado en contexto de tags duales UHF+DESFire EV3
- [[MIFARE]] - Familia Mifare en general
- [[iCLASS]] - HID iCLASS, relacionado con ecosistema HID
- [[Hitag family]] - Tags Hitag de NXP
- [[Control de acceso fisico (PACS)]] - Sistemas de control de acceso fisico
- [[ISO 14443A]] - Estandar HF RFID
- [[ISO 14443B]] - Estandar HF RFID
- [[ISO 15693]] - Estandar HF RFID de vicinity, algo relacionado con comandos hf 15 del PM3
- [[T55xx - T5577]] - Tags LF emuladores, comparacion con tags UHF magic
- [[Tags LF de 125 kHz]] - Tags de baja frecuencia
- [[82xx family]] - Familia de chips 82xx
- [[EM4170]] - Chip EM
- [[EM4305 - EM4469]] - Chips EM LF
- [[ePassport]] - Pasaportes electronicos, mencionado en conversacion lateral
- [[FeliCa]] - Tecnologia FeliCa de Sony
- [[LEGIC Prime]] - LEGIC
- [[LEGIC Advant]] - LEGIC Advant
- [[SEOS]] - HID SEOS
- [[CryptoRF]] - CryptoRF
- [[CIPURSE]] - CIPURSE
- [[Banda magnetica (magstripe)]] - Tarjetas con banda magnetica
- [[Modding de hardware]] - Modificaciones de hardware, relacionado con reverse engineering de lectores
- [[Codigos de barras y Digimarc]] - Codigos de barras
- [[Depotting y teardown de hardware]] - Apertura de hardware, relacionado con ingenieria inversa
- [[DRM en consumibles RFID]] - DRM en RFID
- [[ISO 7816 - Smartcards]] - Smartcards ISO 7816
- [[Tags FDX-B de 134 kHz]] - Tags de frecuencia 134 kHz
- [[Tags en frecuencias poco comunes]] - Tags en frecuencias inusuales
- [[Control de acceso en ascensores]] - PACS en ascensores

---


---

> [!info] Nota
> Las fechas estan en UTC.