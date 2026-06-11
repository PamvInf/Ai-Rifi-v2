---
title: "Tags en frecuencias poco comunes"
aliases:
 - odd-khz-tags
 - frecuencias raras RFID
 - misfit tags
 - bizzaro tags
 - tags exoticos
tags:
 - RFID
 - exotic-freq
 - Proxmark3
date: 2026-06-08
---

# Tags en frecuencias poco comunes

> [!tip] Objetivo de esta nota
> Compartir lecturas de tags no identificados, analizar formas de onda exoticas, y colaborar en la identificacion de modulacion y protocolo de tags fuera de lo comun.

> [!warning] Uso responsable
> Esta nota documenta investigación de seguridad, análisis técnico y modelos de amenaza sobre sistemas RFID/NFC/PACS. Úsala solo en laboratorio, hardware propio o entornos con autorización explícita. No debe aplicarse sobre sistemas ajenos, activos o en producción.

---

## 2. Tags AT5118 / AP4118 - Transporte y Ferrocarril (UHF 902-928 MHz)

### 2.1 Descripcion

Tags de entorno severo para transporte y ferrocarril. Como referencia tecnica se han citado dos documentos con especificaciones:

| Documento | Descripcion |
|-----------|-------------|
| AT5118 Harsh Environment Transportation Tag.pdf | Datasheet del tag |
| 16-0111-001-Rev-A AP4118 Rail Tag Programmer.pdf | Especificacion del programador/reader |

### 2.2 Detalles tecnicos

| Parametro | Valor |
|-----------|-------|
| Frecuencia | 902-928 **MHz** (UHF) |
| Uso tipico | Semi-trailers, casas de troncos, transporte pesado |


> [!info] Lectura con Proxmark3
> Estos tags UHF estan fuera del rango nativo del Proxmark3 (que opera en LF 125/134 kHz y HF 13.56 MHz). Se necesitaria un lector UHF dedicado o un addon UHF.

---

## 3. Tags de 25 kHz - Consulta sin resolucion



| Detalle | Valor                                |
| ------------------------- | ------------------------------------ |
| Frecuencia | 25 kHz                               |
| Respuesta de la comunidad | No documentada; no se conocen tags operando a 25 kHz |
| Estado | Sin resolucion                       |

> [!warning] Frecuencia extremadamente baja
> 25 kHz esta muy por debajo del rango estandar LF (125-134 kHz). Si estos tags existen, requeririan hardware completamente personalizado para lectura. No hay evidencia de soporte en Proxmark3.

---

## 4. Tag Keri / Farpointe / ZKTeco - Gimnasio (LF 125 kHz)

### 4.1 Descripcion del problema

Tag usado para acceso en un gimnasio (EE.UU., aprox. 2017). No pudo ser leido por:

- **ACR122U** - sin lectura
- **Flipper Zero** (RFID y NFC) - sin lectura
- **Proxmark3** (LF y HF) - sin lectura

### 4.2 Identificacion visual

| Caracteristica    | Detalle                                               |
| ----------------- | ----------------------------------------------------- |
| Logo              | Piramide (identificado en comunidad como **Farpointe**)           |
| Texto visible     | Muy desgastado, apenas legible                        |
| Posible modelo    | ZKTeco HID 125 kHz Compatible Keyfob HID-Prox-Key-Fob |
| Variante conocida | "K-xxx-12345-1k" son MFC 1K                           |
| Chip probable     | t5577 (hipotesis de comunidad)                                        |

### 4.3 Comandos ejecutados y resultados

#### Lectura directa fallida

```
[usb] pm3 --> lf search
[=] Note: False Positives ARE possible
[=]
[=] Checking for known tags...
[=]
[-] No known 125/134 kHz tags found!
[=] Couldn't identify a chipset
```

#### Comando Keri especifico - sin resultado

```
[usb] pm3 --> lf keri reader
```

> Sin output reportado = tag no respondio al formato Keri.

#### Captura manual y analisis de onda

```
[usb] pm3 --> lf read
[+] Got 39711 samples
```

Se guardo el archivo: `unknown.pm3`

El archivo fue cargado y analizado de la siguiente forma:

```
[usb] pm3 --> data load -f unknown.pm3
[+] loaded 39,711 samples

[usb] pm3 --> data modulation
[+] Found [1] possible matches for modulation.
[=] --[1]---------------
[=] Modulation........ FSK2
[=] Bit clock......... RF/50
[=] Approx baudrate... 2500 baud
[+] Field Clocks...... FC/10, FC/8

[usb] pm3 --> data rawdemod --fs
[+] FSK2 decoded bitstream
[=] -----------------------
[+] DemodBuffer:
[+] 01001001111111111111111000111110
[+] 11111110111111101111111011000100
[+] 11111011111011111011110011000111
[+] 01101000100110000110001010000000
```

> [!info] Resultado del analisis
> En el analisis de comunidad se identifico modulacion **FSK2** con Field Clocks FC/10 y FC/8. El bitstream se repite en 4 bloques (se truncan por ser repetitivos). Formato no reconocido por los comandos estandar de Proxmark3.

### 4.4 Diagnostico

| Criterio | Evaluacion |
|----------|------------|
| Tag danado? | No se descarta, pero se obtuvo señal |
| Formato propietario? | Probable - FSK2 detectado pero no identificado |
| Chip | Probablemente t5577 |
| Solucion | Analisis manual del waveform con `data modulation` y `data rawdemod` |

> [!tip] Leccion aprendida
> Cuando `lf search` falla, no significa que el tag este muerto. Usar `lf read` seguido de `data load` + `data modulation` + `data rawdemod` para analisis manual de la forma de onda.

---

## 5. Implante medico Miethke M-SCIO (LF ~133 kHz)



### 5.1 Descripcion del dispositivo

| Parametro | Valor |
|-----------|-------|
| Dispositivo | Implante cerebral Miethke M-SCIO |
| Funcion | Lee datos de presion intracraneal |
| Frecuencia | ~133 kHz (segun manual) |
| Tipo | LF RFID - tag no estandar |
| Reader oficial | Conector tipo M12 8-Pin (identificado en comunidad) |

> [!warning] Dispositivo medico implantado
> Este es un implante cerebral que lee presion intracraneal. No es un tag RFID convencional. Cualquier interaccion debe hacerse con extremo cuidado y conocimiento de las implicaciones.

### 5.2 Foro de referencia

Hilo en Dangerous Things:
https://forum.dangerousthings.com/t/medical-implant-reading-miethke-m-scio/23525

### 5.3 Desafios de lectura

| Problema | Detalle |
|----------|---------|
| Modulacion desconocida | Se probo NR, PSK y ASK. PSK dio los resultados mas confiables |
| Formato de datos | 3 segmentos separados que podrian corresponder a 3 campos de datos en el CSV del dispositivo oficial |
| Numero de lecturas | ~50 intentos, media docena con lectura limpia |
| Frecuencia exacta | Manual dice 133 kHz; se probo 134 kHz tambien |

### 5.4 Analisis de modulacion

Una hipotesis tecnica planteada es que la señal seria **FSK**, basandose en la apariencia visual: se observan tramos de linea mas juntos y mas separados (variacion de frecuencia) en lugar de tramos mas altos y mas bajos (variacion de amplitud). Tambien se apunto que el sample rate podria ser demasiado bajo y estar perdiendo muestras.

> [!info] Modulacion detectada vs probada
> - **NR** (Non-Return): Lectura parcial
> - **PSK**: Resultados mas confiables
> - **ASK**: Lectura parcial
> - **FSK**: Sugerido por analisis visual
> - **Conclusion**: No se determino definitivamente

### 5.5 Sniffing del reader oficial

En un caso practico se logro capturar sniffing del reader oficial mientras leia el implante:

#### Dificultades durante el sniffing

| Problema | Workaround |
|----------|------------|
| Proxmark entre reader e implante causaba errores | Colocar tag y PM3 juntos, luego presentar al reader |
| Reader detectaba interferencia del PM3 | Usar trigger mas alto (valor 20) |
| Antena oficial con conector no estandar | Antena lateral en angulo de 45 grados |

#### Tecnica de sniffing

> [!tip] Tecnica de sniffing recomendada
> Para sniffear, colocar la tarjeta/tag y el PM3 juntos y luego presentarlos al reader. Intentar con un valor de trigger mas alto si el reader tiene un campo fuerte.

#### Comando con parametro de sniffing mejorado

En comunidad se ha recomendado usar el parametro `-@` para mejorar la captura:

```
lf sniff -@
```

> [!warning] Limitacion en este caso
> En el caso reportado no se pudo usar sniffing directo porque el reader oficial detectaba la presencia del Proxmark y dejaba de funcionar. Fue necesario usar un trigger alto e introducir una antena lateral en el orificio de la antena del reader oficial.

### 5.6 Analisis del sniff capturado

- Se observo **carrier signal bleeding over** (señal portadora sangrando)
- Se capturaron ~30 scans con datos
- Amplitud mayor observada cerca del final de la trama en el plot
- El `demod` de Proxmark no pudo decodificar limpiamente

### 5.7 Hardware del reader oficial

El conector del reader fue identificado en comunidad como **M12 8-Pin**, comun en aplicaciones militares/aviacion.

### 5.8 Estado final

| Aspecto | Estado |
|---------|--------|
| Modulacion confirmada | No |
| Protocolo identificado | No |
| Handshake requerido? | Probable - lectura directa no coincide con sniffing del reader |
| Datos decodificados | No |
| Siguiente paso | Capturar mas datos con mejor antena/posicionamiento |

> [!warning] Posible handshake
> La diferencia entre la lectura directa del PM3 y el sniffing del reader oficial sugiere que el implante podria requerir un handshake o comando especifico antes de transmitir datos. Esto es consistente con dispositivos medicos que solo transmiten bajo demanda.

---

## 6. Tags Cotag - Lectura fallida

**Caso reportado en comunidad**

| Detalle | Valor |
|---------|-------|
| Tag | Cotag |
| Resultado | No leido (el tag Cotag no respondio) |
| Reader | Tampoco respondio al tag |
| Contexto | Interes de la comunidad en obtener lecturas de tags Cotag |

> [!info] Referencia anterior
> En discusiones previas de comunidad ya se habia mencionado el interes por capturar lecturas de tags Cotag y por disponer de mas muestras de este tipo para investigacion.


---

## 7. Referencias y recursos externos

### 7.1 Documentos tecnicos

| Recurso | URL / Referencia |
|---------|-------------------|
| AT5118 Harsh Environment Transportation Tag | Datasheet del fabricante (obtenerlo de la fuente oficial) |
| AP4118 Rail Tag Programmer | Especificacion del programador/reader (obtenerla de la fuente oficial) |
| Implante Miethke M-SCIO - Foro | [Dangerous Things Forum](https://forum.dangerousthings.com/t/medical-implant-reading-miethke-m-scio/23525) |

### 7.2 Comunidades relacionadas

| Comunidad | Enlace |
|-----------|--------|
| RF Hackers Sanctuary | https://rfhackers.com/RF-Hackers-Sanctuary/ |

> [!tip] RF Hackers Sanctuary
> Para temas de RF que no son estrictamente RFID (controles remotos, etc.), se recomienda buscar comunidades especializadas en RF.

### 7.3 Archivos de datos compartidos

| Archivo | Descripcion |
|---------|-------------|
| `unknown.pm3` | Captura LF de tag Keri/Farpointe no identificable (39,711 samples) |

---

## 8. Troubleshooting general

### 8.1 Tabla de problemas y soluciones

| #   | Problema                                 | Solucion                                                                                |
| --- | ---------------------------------------- | --------------------------------------------------------------------------------------- |
| 1   | Tag LF no detectado por `lf search`      | Usar `lf read` + `data save` + analisis manual con `data modulation` y `data rawdemod`  |
| 2   | Tag Keri no responde a `lf keri reader`  | Formato probablemente no estandar o tag danado. Analizar waveform manualmente           |
| 3   | Modulacion desconocida en tag medico     | Probar todas las modulaciones: NR, PSK, ASK, FSK. PSK fue la mas confiable en este caso |
| 4   | Sample rate insuficiente al leer         | La señal puede perder muestras. Verificar visualmente en plot                           |
| 5   | Sniffing falla por interferencia del PM3 | Colocar tag y PM3 juntos, luego presentar al reader. No poner PM3 entre reader y tag    |
| 6   | Reader oficial detecta PM3 y falla       | Usar trigger alto (ej: 20) y acercar antena lateral en angulo de 45 grados              |
| 7   | Sniffing con baja calidad                | Usar parametro `-@` para mejorar captura de sniffing                                    |
| 8   | Carrier signal bleeding over en sniff    | Acercar antena de forma gradual, ajustar trigger                                        |
| 9   | Confusion kHz vs MHz                     | Siempre verificar unidades en documentacion tecnica                                     |
| 10  | Tag Cotag no lee                         | Conocido por frecuencias/protocolos no estandar. Pendiente de investigacion             |
| 11  | Tag de 25 kHz                            | Frecuencia fuera de rango del PM3. Sin resolucion                                       |

### 8.2 Flujo de diagnostico para tags no identificados

```
1. lf search --> Si falla, continuar
2. lf read --> Capturar samples
3. data save -f tag --> Guardar para analisis
4. data modulation --> Identificar tipo de modulacion
5. data rawdemod --fs --> Demodular FSK
6. data rawdemod --am --> Demodular ASK/Manchester
7. Analizar bitstream --> Comparar con formatos conocidos
```

> [!tip] Flujo recomendado en comunidad
> Cuando un tag no es reconocido por los comandos automaticos, ejecutar `lf read`, `data save -f filename` y compartir el archivo `.pm3` para analisis por terceros.

### 8.3 Informacion util para identificar tags exoticos

Segun la practica de comunidad, al reportar un tag desconocido conviene proporcionar:

| Informacion | Descripcion |
|-------------|-------------|
| Fotos del tag | Frontal y posterior, con buena iluminacion |
| Fotos del reader | Si esta disponible |
| Datos codificados conocidos | Si se tiene acceso a la base de datos del sistema |
| Region / ubicacion | Donde se usa el sistema |
| Particularidades | Cualquier detalle observable del sistema |
| Muestras adicionales | Si hay mas tags del mismo sistema disponibles |

---

## 9. Comandos Proxmark3 referenciados

### 9.1 Comandos de busqueda y lectura LF

| Comando | Parametros | Descripcion |
|---------|------------|-------------|
| `lf search` | - | Busca automaticamente tags LF conocidos (125/134 kHz) |
| `lf read` | - | Captura samples LF del campo |
| `lf keri reader` | - | Intenta leer un tag con formato Keri |
| `lf sniff` | `-@` | Captura sniffing LF. El parametro `-@` mejora la calidad de captura |

### 9.2 Comandos de analisis de datos

| Comando | Parametros | Descripcion |
|---------|------------|-------------|
| `data load` | `-f <archivo>` | Carga un archivo de samples previamente guardado |
| `data save` | `-f <archivo>` | Guarda los samples capturados a archivo |
| `data modulation` | - | Analiza la modulacion de los samples cargados |
| `data rawdemod` | `--fs` | Demodula usando FSK |
| `data rawdemod` | `--am` | Demodula usando ASK/Manchester |

### 9.3 Ejemplo completo: analisis de tag desconocido

```
# Paso 1: Capturar samples
[usb] pm3 --> lf read
[+] Got 39711 samples

# Paso 2: Guardar para compartir
[usb] pm3 --> data save -f unknown_tag

# Paso 3: Analizar modulacion
[usb] pm3 --> data modulation
[+] Found [1] possible matches for modulation.
[=] Modulation........ FSK2
[=] Bit clock......... RF/50
[=] Approx baudrate... 2500 baud
[+] Field Clocks...... FC/10, FC/8

# Paso 4: Demodular
[usb] pm3 --> data rawdemod --fs
[+] FSK2 decoded bitstream
```

---

## 10. Temas relacionados (crosslinks)

- [[Proxmark3 comandos LF]] - Referencia completa de comandos LF
- [[Proxmark3 sniffing]] - Tecnicas avanzadas de sniffing
- [[RFID modulaciones]] - FSK, ASK, PSK, NR explicadas
- [[Tags LF 125-134 kHz]] - Tags de baja frecuencia estandar
- [[Tags UHF]] - Tags de ultra alta frecuencia
- [[t5577]] - Chip LF regrabable comun en tags exoticos
- [[Analisis de waveform]] - Tecnicas de analisis manual de formas de onda
- [[Implantes RFID]] - Tags implantables y sus particularidades
- [[Troubleshooting Proxmark3]] - Solucion de problemas generales del PM3

---

