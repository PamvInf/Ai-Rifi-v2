---
title: "Tags FDX-B de 134 kHz"
aliases:
 - 134kHz
 - FDX-B
 - Animal Tags
 - LF 134
 - ISO 11784/11785
 - HDX tags
 - LF animal RFID
tags:
 - 134kHz
 - FDX-B
 - animal-tags
 - Proxmark3
date: 2026-06-08
---

# Tags FDX-B de 134 kHz



---

## Tabla de Contenidos

- [[#1. Fundamentos del Protocolo FDX-B / HDX]]
- [[#2. Formato HDX (Half Duplex)]]
- [[#3. Estructura del ID FDX-B (ISO 11784/11785)]]
- [[#4. Comandos Proxmark3 para 134 kHz]]
- [[#5. Lectura de Chips de Animales (Mascotas)]]
- [[#6. Clonacion de Tags FDX-B]]
- [[#7. Lectura de Temperatura en Implants]]
- [[#8. HDX - Half Duplex (Protocolo y Sniffing)]]
- [[#9. Tags EM4305 y EM4x05 - Passwords y Tearoff]]
- [[#10. Antenas y Configuracion Hardware para 134 kHz]]
- [[#11. Troubleshooting]]
- [[#12. Referencias y Recursos Externos]]

---

## 1. Fundamentos del Protocolo FDX-B / HDX

Los tags de animal operan en la banda de **134.2 kHz** (LF - Low Frequency) y siguen los estandares **ISO 11784 / ISO 11785**. Existen dos modos de operacion principales:

| Modo | Significado | Descripcion |
|------|-------------|-------------|
| **FDX-B** | Full Duplex - Version B | El tag transmite simultaneamente mientras el reader emite el campo. Codificacion FSK. |
| **HDX** | Half Duplex | El reader carga el tag (50ms), luego apaga el campo y escucha la respuesta del tag. |

> [!info] Frecuencia de operacion
> La frecuencia nominal es **134.2 kHz**. Sin embargo, muchos tags FDX-B pueden ser leidos con antenas sintonizadas a **125 kHz** con rendimiento reducido, ya que ambas frecuencias estan lo suficientemente cerca.

> [!tip] Lectura con antena 125 kHz
> Si el factor Q de tu antena 125 kHz es bajo, podra leer tags de 134 kHz con resultados aceptables. No es necesario cambiar la antena para lecturas basicas, pero para distancia de lectura optima y fiabilidad, se recomienda antena dedicada de 134 kHz.

---

## 2. Formato HDX (Half Duplex)

El protocolo HDX ha sido documentado en discusiones de comunidad:

```
HDX format
134.2 kHz, FSK,
encoding NRZ

8b hdr 01111110
64b identification code (lsb -> msb)
16b crc
24b trailer
```

### Secuencia de operacion HDX

1. El reader envia una senal de carga a **134.2 kHz** durante **15-50 ms** (tipicamente 50ms)
2. El reader apaga el campo y espera **~3 ms**
3. El tag responde con modulacion **FSK** usando dos frecuencias:
 - Bit LOW: **134.2 kHz** (tipico 134.7 kHz) - duracion ~118.8 us
 - Bit HIGH: **125 kHz** (tipico 123.7 kHz) - duracion ~129.3 us
4. Cada bit toma **16 ciclos RF** para transmitir
5. La respuesta del transponder dura siempre **menos de 20 ms**
6. Paquete completo: 64 bits data + 8 bits header + 16 bits CRC + 24 bits trailer = 127 bits
7. A ~50% duty cycle: 127 bits * 16 ciclos = ~15 ms de datos

> [!warning] HDX no soportado nativamente
> En discusiones de comunidad se ha observado que **el Proxmark3 no soporta tags HDX de forma nativa**. No existe un comando directo para leer/emular HDX. Se requiere analisis manual con sniffing y osciloscopio.
> **Estado:** observado en comunidad / pendiente de validar con builds recientes.

---

## 3. Estructura del ID FDX-B (ISO 11784/11785)

Ejemplo de salida completa de un tag FDX-B leido con Proxmark3:

```
[+] FDX-B / ISO 11784/5 Animal
[+] Animal ID 982-0003658XXXXX
[+] National Code 0003658XXXXX (0x15CEXXXX)
[+] Country Code 982 - 24 Pet Watch (Allflex)
[+] Reserved/RFU 0 (0x0000)
[+] Animal bit set? True
[+] Data block? False [value 0x0]
[+] RUDI bit? False
[+] User Info? 0 (RFU)
[+] Replacement No? 0 (RFU)
[+] CRC-16 0x85A6 (ok)
[+] Raw 62 B4 73 A8 XX XX XX

[+] Valid FDX-B ID found!
```

### Campos del ID FDX-B

| Campo | Bits | Descripcion |
|-------|------|-------------|
| Animal ID | - | Compuesto por Country Code + National Code |
| National Code | 38 bits | Codigo unico del animal dentro del pais |
| Country Code | 10 bits |Codigo del pais (ej: 999 = DIN 96, 982 = Allflex/24PetWatch) |
| Reserved/RFU | 1 bit | Reservado para uso futuro |
| Animal bit | 1 bit | Indica si es un animal (True) o un tag de otro tipo |
| Data block | 1 bit | Indica si hay datos extendidos (temperatura, etc.) |
| RUDI bit | 1 bit | Reservado |
| User Info | - | Informacion de usuario |
| Replacement No | - | Numero de reemplazo |
| CRC-16 | 16 bits | Chequeo de integridad |

> [!info] No hay nombre en el tag
> Los chips de animal **NO contienen el nombre del animal**. Solo almacenan un Animal ID. El nombre y datos del dueno se buscan en una base de datos externa usando ese ID. La mayoria de tags FDX-B son de **solo lectura** (write-once).

---

## 4. Comandos Proxmark3 para 134 kHz

### Configuracion LF para 134 kHz

| Comando | Parametro | Descripcion |
|---------|-----------|-------------|
| `lf config` | `--134` | Configura la frecuencia LF a 134.2 kHz |
| `lf config` | `-f 134` | Alternativa para configurar frecuencia a 134 kHz |
| `lf config` | `--reset` | Resetea la configuracion LF a valores por defecto |
| `lf config` | `-b 4` | Bits por sample (raramente necesario modificar) |
| `lf config` | `--dec 3` | Decimacion (no jugar con esto, raramente necesario) |
| `lf config` | `-t 2` | Threshold - nivel minimo de senal para iniciar captura |
| `lf config` | `--trig 20` | Configura el trigger |

> [!warning] Sobre decimacion y bits por sample
> Recomendacion de comunidad: no modificar la decimacion ni los bits por sample salvo necesidad concreta; rara vez hace falta tocarlos. Mantener estos valores en default a menos que sepas exactamente lo que haces.

### Lectura de tags

| Comando | Parametro | Descripcion |
|---------|-----------|-------------|
| `lf search` | - | Busqueda automatica de tags LF (incluye 134 kHz / FDX-B) |
| `lf fdx read` | - | Lee un tag FDX-B especificamente |
| `lf fdx reader` | `-@` | Lectura continua de tags FDX-B (loop hasta Enter) |
| `lf read` | - | Captura generica de senal LF (Tag Talk First) |
| `lf sniff` | - | Modo solo escucha (no emite campo) |
| `lf tune` | `--mix` | Sintoniza antena, util para localizar posicion de implant |

### Guardado y analisis de datos

| Comando | Parametro | Descripcion |
|---------|-----------|-------------|
| `data save` | `-f <nombre>` | Guarda captura en archivo .pm3 |
| `data plot` | - | Visualiza la forma de onda de la captura |

### Sniffing HDX (manual)

Secuencia recomendada para capturar senal HDX:

```bash
lf config --reset
lf config --134 --trig 20
lf sniff
data save -f <nombre_archivo>
```

Secuencia para captura basica:

```bash
lf config -f 134
lf read
data save -f <nombre_archivo>.pm3
```

> [!tip] Diferencia entre lf read y lf sniff
> - `lf read` - El PM3 emite un campo para activar tags Tag-Talk-First. No muestra nada en pantalla, solo captura datos.
> - `lf sniff` - El PM3 solo escucha, NO emite campo. Ideal para capturar comunicacion entre un tag y un reader externo (HDX).

### Clonacion

| Comando | Parametro | Descripcion |
|---------|-----------|-------------|
| `lf em 410x clone` | `--uid <UID>` | Clona un UID EM410x a un tag writable |
| `lf fdx clone` | `--national <code>` | Clona tag FDX-B con national code especifico |
| `lf fdx clone` | `--country <code>` | Clona tag FDX-B con country code |
| `hf mfu dump` | - | Dump de tag UltraLight (HF) |
| `hf mfu restore` | `-f <archivo>` | Restaura dump a tag blank |
| `hf mfu setuid` | - | Establece UID en magic tag UF |

### Password check EM4x05

| Comando | Parametro | Descripcion |
|---------|-----------|-------------|
| `lf em 4x05 chk` | - | Verifica passwords conocidas contra tag EM4x05 usando diccionario |

> [!warning] Peligro con passwords en T5577
> Advertencia documentada en comunidad: intentar passwords sobre un T5577 que **no** tiene password configurado puede **brickear el tag** de forma permanente. Solo intentar passwords si estas seguro de que el tag tiene una configurada. En EM4x05 es seguro (no hay ambiguedad de comandos).

---

## 5. Lectura de Chips de Animales (Mascotas)

### Localizacion del chip

El chip de un animal (perro/gato) se implanta tipicamente entre o cerca de las **omoplatos (shoulder blades)** / zona baja del cuello.

### Tecnica de lectura con Proxmark3 RDV4

1. **Voltear la antena** del RDV4 para exponer el lado inferior
2. Usar la **punta de la antena** (lado perpendicular al implant) para obtener mejor acoplamiento
3. Ejecutar lectura continua:
```
lf fdx reader -@
```
4. Mover lentamente por la zona de los omoplatos hasta encontrar el chip

> [!tip] Usar lf tune para localizar el chip
> Usar `lf tune --mix` para identificar la posicion del chip. Una vez localizada la mejor direccion, leer con `lf fdx reader -@` o incluso con Flipper Zero.
> Referencia Flipper: https://docs.flipper.net/rfid/animal-microchips#Wvb0G

> [!info] El PM3 no es ideal para uso movil
> En la practica se ha observado que el Proxmark3 no destaca en aplicaciones moviles ni de campo. Para lectura de chips in-vivo, dispositivos como el Flipper Zero pueden ser mas practicos una vez localizado el chip.

### Lectura a traves de jeringa

Los tags FDX-B dentro de jeringas esteriles pueden ser leidos, aunque la aguja metalica puede interferir parcialmente con el acoplamiento. La alineacion es mas critica en estas condiciones.

### Tipos de chips de mascota

| Tipo | Writable? | Notas |
|------|-----------|-------|
| EM4305 | Si (con password/tearoff) | Algunos pet chips usan este chip |
| EM4100/EM410x | No | Solo lectura, ID fijo |
| Propietarios | No | Encriptados, no decodificables con PM3 |
| Fofia HT001 | No (protocolo propietario) | Requiere reader especifico para temperatura |

---

## 6. Clonacion de Tags FDX-B

### Chips compatibles para escribir FDX-B

| Chip | Escribible? | Metodo |
|------|-------------|--------|
| **EM4305** | Si | Si no tiene password desconocido, o via tearoff attack |
| **T5577** | Si | Programmable para FDX-B |

> [!tip] Codificar FDX-B en EM4305/T5577
> En discusiones de comunidad se ha observado que tanto el EM4305 como el T5577 pueden codificarse arbitrariamente como FDX-B. Ambos chips son flexibles y pueden configurarse para emular el protocolo FDX-B.

### Flujo de clonacion LF (EM410x)

```bash
# 1. Buscar el tag
lf search

# 2. Clonar el UID a un tag writable
lf em 410x clone --uid <UID_LEIDO>
```

### Flujo de clonacion HF (Mifare UltraLight)

```bash
# 1. Dump del tag original
hf mfu dump

# 2. Restaurar en tag blank
hf mfu restore -f hf-mfu-<UID>-dump.bin
```

> [!warning] Formato de archivo para restore
> El comando `hf mfu restore` requiere archivos en formato `.bin`. Si tienes un `.eml`, usar el script de conversion:
> ```
> script run dumptoemul -i dumpdata.bin
> ```

### Problemas comunes al clonar

- **Error de escritura:** Verificar que el directorio de trabajo tenga permisos de escritura (especial en WSL)
- **Formato incorrecto:** `hf mfu eload` requiere `.eml`, mientras que `hf mfu restore` usa `.bin`
- **Tags write-once:** Muchos pet chips son de unica escritura y no pueden ser modificados

---

## 7. Lectura de Temperatura en Implants

### Bio Thermo (FDX-B con sensor de temperatura)

Algunos implants FDX-B incluyen un sensor de temperatura. El campo "Data block" debe tener un valor diferente de cero:

```
[+] Data block? True [value 0x165]
```

El valor extendido contiene la temperatura codificada:

```c
uint8_t bt_par = (extended & 0x100) >> 8;
uint8_t bt_temperature = extended & 0xff;
uint8_t bt_calc_parity = (bitcount32(bt_temperature) & 0x1) ? 0 : 1;
uint8_t is_bt_temperature = (bt_calc_parity == bt_par) && !(extended & 0xe00);
```

### Procedimiento para leer temperatura

1. Verificar que el tag soporta temperatura (`Data block? True`)
2. Leer con:
```bash
lf read
data save -f lf_fdx_temp
```
3. Compartir el archivo `.pm3` para analisis si la temperatura no se muestra

### Caso practico: Implant Fofia HT001

**Contexto:** Implant Fofia HT001 (fabricacion china) que no mostraba lectura de temperatura con el Proxmark3.

**Observaciones:** El fabricante (Fofia/Doowa Tech) exige usar su reader PT200T propietario. El chip funciona en modo TTF (Tag Talk First) y RTF (Reader Talk First), requiriendo comandos especificos no documentados para extraer datos del sensor. En el analisis del dump se observo que el data block estaba completamente en ceros, sin datos de temperatura accesibles.

**Implicaciones practicas:** No todos los implants "con temperatura" son compatibles con el PM3. Si el Data Block esta en cero, el chip puede requerir un protocolo propietario para activar el sensor.

**Estado:** observado en comunidad / no resuelto con PM3.

> [!warning] Implant Fofia HT001 - Temperatura no accesible con PM3
> Fuentes:
> - Reader: Doowa Tech PT200T
> - Tag: Fofia HT001
> - https://www.fofiatag.com/temperature-microchip-syringe
> - http://en.fofia.com/uploadfile/2022/0522/1653153993907665.pdf

---

## 8. HDX - Half Duplex (Protocolo y Sniffing)

### Estado del soporte en Proxmark3

> [!warning] HDX NO esta soportado nativamente
> El Proxmark3 no tiene comandos dedicados para leer/emular tags HDX. Se requiere analisis manual con sniffing, osciloscopio y procesado de senal.

### Experimentos de sniffing HDX (caso practico de comunidad)

> [!note] Estado
> Observacion procedente de discusiones tecnicas de comunidad. Valor como pista de investigacion; validar con muestras propias, documentacion publica o pruebas reproducibles.

#### Setup experimental

```
1. Antena de reader HDX
2. Tag (implant en su bolsa plastica)
3. Bobina de antena de T5577 clamshell (conectada al osciloscopio como antena inductiva)
 - Todas las antenas alineadas entre si
```

#### Captura de datos HDX

Secuencia para capturar comunicacion entre reader y tag HDX:

```bash
# Configurar PM3 para 134 kHz
lf config --134 -t 2
lf sniff
data save -f test_hdX.pm3
```

#### Analisis de frecuencias FSK

| Parametro | Valor |
|-----------|-------|
| Frecuencia muestreo PM3 (134 kHz) | ~7.45 us por sample |
| Frecuencia muestreo PM3 (125 kHz) | ~8 us por sample |
| Bit LOW (134 kHz) | ~14.875 samples por ciclo |
| Bit HIGH (125 kHz) | ~16.125 samples por ciclo |
| Carga del reader | 50 ms (134.2 kHz) |
| Respuesta del tag | Max 20 ms |
| Espera post-carga | ~3 ms |

#### Interpretacion de la captura

- Al muestrear a 125 kHz una senal de 134 kHz: se ven **valores constantes** (muestra siempre en el mismo punto del ciclo)
- Al muestrear a 125 kHz una senal de 125 kHz: se ven **valores constantes perfectos**
- Al muestrear a 134 kHz una senal de 125 kHz: se ven **valores que varian lentamente** (deriva de fase)
- Esto permite distinguir bits HIGH y LOW en la modulacion FSK

> [!tip] Configurar threshold correctamente
> El parametro threshold (`-t`) en `lf config` determina el nivel minimo de senal para iniciar la captura. Un threshold muy bajo captura ruido; uno muy alto puede perder la senal. **El threshold NO pone a cero muestras por debajo** - determina cuando empezar a capturar.

### Capturas de referencia

Se obtuvieron tres archivos de captura significativos:

| Archivo | Contenido | Descripcion |
|---------|-----------|-------------|
| `test-0_clean_charge.pm3` | Solo senal de carga | Reader sin tag cerca - solo la onda de 134.2 kHz de carga |
| `test-4_clean_key_mod.pm3` | Modulacion del tag | Tag contra PM3, reader lejos - senal limpia del tag |
| `test-8_wavy_charge.pm3` | Carga + modulacion | Tag contra reader, PM3 en medio - ambas senales |

---

## 9. Tags EM4305 y EM4x05 - Passwords y Tearoff

### Identificacion del chip

El Proxmark3 puede identificar el chip subyacente de un tag FDX-B. Si el tag es un **EM4305**, es potencialmente escribible.

```bash
lf search
# La salida indicara si es un EM4305 u otro chip
```

### Password check en EM4x05

```bash
lf em 4x05 chk
```

Ejemplo de salida exitosa documentada en comunidad:
```
[+] Loaded 124 keys from dictionary file
[=] testing 00000000
[!] no answer from tag
[=] testing 51243648
[!] no answer from tag
[=] testing 000D8787
[+] found valid password [ 000D8787 ]
```

> [!warning] "No answer from tag" puede ser mal acoplamiento
> Los mensajes "no answer from tag" durante password check pueden deberse a mal acoplamiento antena-tag (especialmente con implants cilindricos de vidrio), no necesariamente a passwords incorrectas.

### Tearoff Attack

El ataque **tearoff** permite desbloquear la escritura en chips EM4305 que tienen los lock bits activados. Funciona interrumpiendo la escritura en un momento critico.

**Referencia:** Buscar "tearoff" en el repositorio `em4305-4469` para documentacion detallada.

> [!tip] EM4x05 vs T5577 - Seguridad del password check
> - **T5577:** Intentar passwords aleatorios en un tag SIN password puede **brickearlo** permanentemente
> - **EM4x05:** Seguro para intentar passwords - no hay ambiguedad de comandos

---

## 10. Antenas y Configuracion Hardware para 134 kHz

### Antenas dedicadas

| Hardware | Frecuencia | Notas |
|----------|------------|-------|
| Antena LF RDV4 (default) | 125 kHz | Puede leer 134 kHz con rendimiento reducido |
| Antena LF RDV4 134 kHz | 134.2 kHz | Optima para tags de animal |
| Antena LF PM3 Easy | 125 kHz | Voltaje tipico mas bajo que RDV4 (~30V vs ~65V) |
| Antena flipper Zero LF | 125/134 kHz | Compatible para lectura de chips de animal |

### RDV4.01 - Switch de antena

El **RDV4.01** tiene un switch fisico para alternar entre 125 kHz y 134 kHz.

### Voltear la antena RDV4 para leer animales

Para leer chips implantados en animales, se recomienda:

1. **Extraer la antena** del cuerpo del RDV4 (no dejarla pegada al PCB)
2. Usar la **punta inferior** de la antena volteada, **perpendicular** al implant
3. Esto mejora dramaticamente el acoplamiento con implants cilindricos

### Antena para PM3 Easy

Los PM3 Easy tienen antenas LF con voltaje mas bajo. Se puede mejorar:

- Modificar la antena LF existente para mejor acoplamiento
- Reemplazar con antena de RDV4 (mayor voltaje, ~65V)
- Habilitar Bluetooth y flash correcto en Makefile.platform

> [!warning] Firmware correcto para PM3 Easy
> Observacion de comunidad: si el PM3 muestra "RDV4 on generic device", el firmware no es el correcto. Editar `Makefile.platform` para seleccionar el modelo correcto (PM3 Easy). Esto afecta especialmente la modulacion 14b y el rendimiento de la antena.

### Configuracion lf config para 134 kHz

```bash
# Resetear a valores default
lf config --reset

# Configurar para 134 kHz con trigger 20
lf config --134 --trig 20

# Leer
lf read

# Guardar captura
data save -f <nombre_archivo>
```

---

## 11. Troubleshooting

### Tabla de Problemas y Soluciones

| #   | Problema                                                                | Solucion                                                                                                                             |
| --- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | **UART write time-outs durante lf read**                                | No modificar decimation ni bits-per-sample. Usar `lf config` con valores default.                                                    |
| 2   | **Tag FDX-B no se lee con `lf fdx read` pero si con `lf search`**       | Configurar frecuencia a 134 kHz: `lf config --134` o `lf config -f 134`                                                              |
| 3   | **Error al escribir dump: permiso denegado (WSL)**                      | WSL inicia en directorio del sistema. Cambiar a directorio con permisos: `cd ~` o `cd /mnt/c/...`                                    |
| 4   | **Formato incorrecto: `hf mfu eload` requiere .eml pero se tiene .bin** | Usar `hf mfu restore -f archivo.bin` o convertir con `script run dumptoemul -i dumpdata.bin`                                         |
| 5   | **`hf mfu setuid` falla**                                               | Usar `hf mfu restore` en su lugar para escribir en tag blank                                                                         |
| 6   | **No se encuentra temperatura en implant FDX-B**                        | Verificar que "Data block?" no sea cero. Si es cero, el sensor puede no estar activado o ser protocolo propietario (ej: Fofia HT001) |
| 7   | **No se puede leer chip de mascota (perro/gato)**                       | Voltear antena RDV4, usar la punta perpendicular al implant, escanear entre omoplatos con `lf fdx reader -@`                         |
| 8   | **"RDV4 on generic device" mostrado incorrectamente**                   | Editar `Makefile.platform` para seleccionar modelo correcto del PM3                                                                  |
| 9   | **No se puede leer tag HDX**                                            | HDX no esta soportado nativamente. Usar `lf sniff` + osciloscopio + analisis manual                                                  |
| 10  | **No se puede escribir en pet chip EM4305**                             | Verificar si tiene password: `lf em 4x05 chk`. Si lock bits activos, intentar tearoff attack                                         |
| 11  | **8 ceros en blanco en Animal ID con `lf fdx clone`**                   | Probar con national code de 12 digitos: `--national 123456781337`                                                                    |
| 12  | **lf read no muestra nada en pantalla**                                 | `lf read` no muestra output - captura datos internamente. Usar `data plot` para visualizar                                           |
| 13  | **Chip de auto japonés (90s) no se lee en 134 kHz**                     | Puede necesitar antena dedicada de 134 kHz o acoplamiento mejorado                                                                   |
| 14  | **No se pueden leer tags Miwa en 134 kHz**                              | Usar `lf sniff` para capturar comunicacion tag-reader, luego `data plot` para analisis                                               |

### Problemas especificos de lectura de implants

> [!warning] Lectura de implants es dificil con PM3
> Los implants cilindricos de vidrio tienen una antena muy pequena, lo que hace el acoplamiento con el PM3 desafiante. Tecnicas:
> - Usar `lf tune --mix` para encontrar la posicion optima
> - Antena volteada y perpendicular
> - Lectura continua con `lf fdx reader -@`
> - Considerar Flipper Zero como alternativa mas practica para campo

---

## 12. Referencias y Recursos Externos

### Protocolo y Estándares

| Recurso | URL |
|---------|-----|
| ISO 11784/11785 - Wikipedia | https://en.wikipedia.org/wiki/ISO_11784_and_ISO_11785 |
| HDX Animal ID Protocol (Priority1Design) | https://www.priority1design.com.au/hdx_animal_identification_protocol.html |
| TI RFID Reference Guide (TMS37157/scbu037) | https://www.ti.com/lit/ug/scbu037/scbu037.pdf |

### Hardware y Chips

| Recurso | URL / Referencia |
|---------|-----------------|
| Fofia HT001 Temperature Microchip | https://www.fofiatag.com/temperature-microchip-syringe |
| Fofia Datasheet | http://en.fofia.com/uploadfile/2022/0522/1653153993907665.pdf |
| Doowa Tech PT200T Reader | Reader propietario para Fofia HT001 |
| RFID Injectable Animal Temp Sensor | https://www.animal-microchip.com/sale-31650708-rfid-injectable-animal-temperature-sensor-chip-in-2-12-12mm-glasstag.html |
| EM4305 Tearoff Info | Repositorio `em4305-4469` - buscar "tearoff" |
| PM3 Antennas Wiki | https://github.com/Proxmark/proxmark3/wiki/antennas |
| Flipper Zero - Animal Microchips Guide | https://docs.flipper.net/rfid/animal-microchips#Wvb0G |

### Foros y Discusiones

| Recurso | URL |
|---------|-----|
| Dangerous Things Forum - XBT & Proxmark | https://forum.dangerousthings.com/t/xbt-and-proxmark/3134/4 |
| Reddit - Feline Tag FDX-B | https://www.reddit.com/r/RFID/comments/phy2ig/ |
| Flipper Forum - TI HDX | https://forum.flipper.net/t/texas-instrument-hdx-123-2khz-134-2khz-id4c-ti-rtp/9426/2 |

### Comandos Cross-Reference

Ver tambien: [[Proxmark3 - Comandos LF]], [[125 kHz - EM410x y T5577]], [[Mifare Classic y UltraLight]], [[Hacking Hardware - Antenas LF]]

---

> [!info] Nota sobre la seccion
> Esta nota es especifica de **134 kHz** (FDX-B, HDX, animal tags). Para temas de **125 kHz** (EM410x, HID, etc.), ver la nota correspondiente.