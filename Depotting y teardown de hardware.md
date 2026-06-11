---
title: "Depotting y teardown de hardware"
aliases:
 - Depotting
 - Hardware teardown
 - Chip-off
 - Epoxy removal
 - PCB depotting
tags:
 - hardware
 - teardown
 - depotting
 - rfid
 - proxmark3
 - reverse-engineering
date: 2026-06-08
---

# Depotting y teardown de hardware



---

## Tabla de Contenidos

- [[#1. Conceptos generales de depotting]]
- [[#2. Metodos y tecnicas de depotting]]
 - [[#2.1 Bano de acetona]]
 - [[#2.2 Calentador IR / Estacion de soldadura]]
 - [[#2.3 Agua hirviendo]]
 - [[#2.4 Cuchillo ultrasonico]]
 - [[#2.5 Herramientas de pre-procesamiento]]
- [[#3. Hardware abierto y teardowns documentados]]
 - [[#3.1 Lectores RFID poteados]]
 - [[#3.2 Tarjetas DESFire - extraccion de chip y antena]]
 - [[#3.3 Tags NFC / DFN-6L]]
 - [[#3.4 HID Signo Reader - puerto serial/debug]]
- [[#4. Quimica y seguridad]]
 - [[#4.1 Sustancias quimicas mencionadas]]
 - [[#4.2 Equipos de proteccion personal (EPP)]]
 - [[#4.3 Gestion de residuos quimicos]]
- [[#5. Teoria de antenas RFID]]
- [[#6. Lecciones aprendidas y mejores practicas]]
- [[#7. Troubleshooting]]
- [[#8. Recursos y referencias]]

---

## 1. Conceptos generales de depotting

> [!info] Definicion
> **Depotting** es el proceso de eliminar el material de encapsulado (epoxy, resina, sellante) que protege componentes electronicos en dispositivos como lectores RFID, tarjetas y PCBs. El objetivo es acceder a los componentes internos para analisis, ingenieria inversa o reparacion.

> [!tip] Contexto en RFID
> El depotting es donde el *RFID hacking* se cruza con el *hardware hacking*. Puede catalogarse bajo **"applied RFID hacking"** dado que abarca multiples disciplinas: quimica, electronica, soldering, y analisis de PCBs.

---

## 2. Metodos y tecnicas de depotting

### 2.1 Bano de acetona

> [!warning] Seguridad
> Usar **siempre** en espacio bien ventilado. Lentes de seguridad, guantes resistentes a quimicos (nitrilo). Nunca cerca de llama abierta.

**Procedimiento documentado experimentalmente en la comunidad:**

1. Colocar el dispositivo (lector, tarjeta, PCB) dentro de un **frasco de vidrio tipo mason** con junta de silicona.
2. Sumergir completamente en **acetona**.
3. Sellar el frasco para evitar evaporacion.
4. Dejar en remojo tiempo variable segun tipo de epoxy (horas a dias).
5. Retirar y limpiar el material ablandado.

> [!tip] Frasco mason
> Se ha observado que la mayoria de lectores de acceso caben dentro de un frasco de vidrio mason estandar (con junta de silicona). El frasco sirve tanto para el bano como para almacenar el dispositivo durante el proceso.

**Ventajas:**
- Razonablemente seguro si se usa con PPE
- Disponible facilmente
- Funciona para la mayoria de epoxys comunes

**Desventajas:**
- Lento (puede requerir dias)
- No funciona con todos los tipos de epoxy
- Gestio de residuos quimicos necesaria

**Referencia Adafruit (2012):** Existe una guia publica de Adafruit sobre como disolver tarjetas con acetona, un proceso simple y accesible para principiantes, referenciada en discusiones de comunidad.

---

### 2.2 Calentador IR / Estacion de soldadura

> [!info] Equipo recomendado
> **Estacion 3-en-1**: Placa calefactora IR + estacion de soldadura + herramienta SMD.
> - Temperatura digital ajustable individualmente
> - Simple, efectiva, buen precio

**Uso especifico para depotting:**

```
Proceso:
1. Colocar el dispositivo poteado en la placa IR
2. Aplicar calor controlado (ajustar temperatura segun epoxy)
3. El epoxy se ablanda como "mantequilla con cuchillo caliente"
4. Trabajar rapidamente antes de que se re-endurezca
5. Tener cuidado de NO derretir toda la soldadura
```

> [!warning] Precaucion critica con calor IR
> En pruebas de depotting se ha observado que algunos epoxys retienen el calor mas tiempo del esperado, lo que puede causar danos no deseados en componentes vecinos si no se controla la temperatura y los ciclos termicos.
> Tambien se ha reportado que trabajar sobre la muestra con la luz IR encendida es dificil, especialmente con unidades basadas en halogeno con filtro. La recomendacion practica es apagar la luz IR mientras se trabaja directamente sobre la pieza.
> **Estado:** observado en comunidad.

**Usos adicionales:**
- **Chip-off** (desoldar chips de PCB)
- **Depotting** (remover epoxy)
- **Surface mounting** (soldar componentes en PCBs no pobladas)

> [!tip] Combinacion IR + hot air
> Una tecnica reportada en comunidad: aunque haya que apagar el IR mientras se trabaja, resulta extremadamente util como **pre-calentamiento** antes de terminar con aire caliente en la etapa final.

---

### 2.3 Agua hirviendo

**Metodo documentado experimentalmente para un lector sin marca ("nondescript"):**

```
Proceso:
1. Colocar cristal roto en el fondo de una olla (evita que el lector toque directamente el metal caliente)
2. Hervir agua
3. Sumergir el lector poteado
4. Hervir hasta que el epoxy se ablande
5. Usar un destornillador para raspar el epoxy
6. Cuando se endurezca de nuevo, volver a sumergir
7. Repetir el ciclo
```

> [!info] Resultado
> Tiempo total: ~**3 horas** de trabajo manual. El metodo funciona pero es laborioso. El cristal roto en el fondo de la olla es critico para evitar quemaduras directas en el PCB.

**Ventajas:**
- Sin quimicos peligrosos
- Materiales disponibles en cualquier cocina

**Desventajas:**
- Muy lento y laborioso
- No tan efectivo como acetona para epoxys duros
- Riesgo de danos por calor excesivo o agua en componentes

---

### 2.4 Cuchillo ultrasonico

En discusiones de comunidad se ha reportado que el **cuchillo ultrasonico** funciona bien para depotting.

> [!tip] Referencia adicional
> Se referencia tambien el recurso **"Hi-intensity deconstruction chronicles of a cryptographic heist"**, relevante especialmente si el objetivo son los **SAMs** (Secure Access Modules).

**Ventajas:**
- Preciso
- Control de profundidad
- No requiere quimicos

---

### 2.5 Herramientas de pre-procesamiento

En discusiones de comunidad se recomienda realizar reconocimiento antes de depotting:

| Herramienta              | Uso                                                                          |
| ------------------------ | ---------------------------------------------------------------------------- |
| Registros FCC            | Buscar compliance records para identificar el dispositivo                    |
| Inspeccion visual        | Buscar voids o evidencia del proceso de manufactura                          |
| Rayos X                  | Ver internamente antes de abrir (identificar componentes y layout)           |
| Otras longitudes de onda | Inspeccion con wavelengths alternativas para mapear internals                |
| IR laser                 | Disolver tinta en documentos (linea de investigacion sobre tamper evidence)  |

> [!tip] Estrategia de sacrificio
> Una estrategia practica documentada: si se dispone de multiples unidades identicas, sacrificar una para entender la construccion antes de trabajar en las demas ("optimizar las probabilidades de exito sacrificando una para hackear muchas").

---

## 3. Hardware abierto y teardowns documentados

### 3.1 Lectores RFID poteados

#### Caso practico: lector generico con epoxy "filler"

**Dispositivo:** Lector RFID generico, fuertemente poteado con epoxy tipo "filler".

```
Proceso seguido:
1. Bano de acetona para ablandar la capa exterior
2. Estacion IR para eliminar el resto del epoxy
3. Calor aplicado funciona como "cuchillo caliente en mantequilla"
```

**Hallazgo:** El tipo de epoxy usado es un "filler" no identificado que retiene calor mas tiempo del esperado.
**Estado:** observado en comunidad.

#### Caso practico: lector sin marca depotteado con agua hirviendo

**Dispositivo:** Lector "nondescript" (sin marca visible).

- Metodo: Agua hirviendo + cristal roto como buffer + destornillador
- Resultado: parcialmente exitoso
- Tiempo: ~3 horas
- **Estado:** confirmado experimentalmente.

#### Caso practico: lector y controlador "muertos" para practica de principiante

**Contexto:** Se reporto un caso en el que se dispuso de un lector supuestamente muerto junto con un controlador muerto, todo poteado, como material de practica.
**Implicaciones practicas:** La recomendacion documentada es empezar con acetona (razonablemente segura) y recurrir a alternativas mecanicas (calor, ultrasonido) segun el tipo de manufactura.

#### Caso practico: duda sobre depotting de un lector LF muerto

**Dispositivo:** Lector LF muerto, con duda sobre si merece la pena el depotting (por ejemplo, en lectores tipo EM4100/EM Marin).

---

### 3.2 Tarjetas DESFire - extraccion de chip y antena

#### Caso practico: extraccion de chip DESFire con acetona

**Dispositivo:** Tarjeta DESFire (preparada para un sistema de control de acceso)

```
Proceso:
1. Sumergir tarjeta en acetona (basado en guia publica de Adafruit, 2012)
2. Esperar a que el encapsulado se vaya pelando
3. Extraer la tarjeta desintegrada
4. El chip queda accesible
```

> [!info] Resultado exitoso
> Se logro extraer el chip DESFire y escanearlo simplemente sosteniendolo de forma aproximada contra el lector. No es necesaria la forma exacta de tarjeta para que funcione.
> **Estado:** confirmado experimentalmente.

**Teoria de antenas observada en este caso:**

> [!warning] La antena DEBE ser un loop
> Para DESFire (HF = 13.56 MHz), la antena:
> - **Debe ser un loop** cerrado
> - Debe tener el **tamano correcto** de bobina
> - Debe estar **alineada** correctamente
> - Cada espira de la bobina trabaja con las demas para crear la induccion necesaria
> - El tamano y forma reales varian segun el diseno, que esta ajustado/matched al chip especifico

**Nota sobre LF:** En el mismo caso se intento leer en LF una tarjeta intacta sin obtener respuesta, lo cual es coherente ya que DESFire es **HF** (13.56 MHz), no LF (125-134 kHz).

---

### 3.3 Tags NFC / DFN-6L

#### Caso practico: tag NFC depotteado que resulto ser un DFN-6L

**Dispositivo:** Tag NFC desconocido

```
Proceso:
1. Depotting del tag
2. Se esperaba encontrar un flip-chip irreparable
3. Se encontro un DFN-6L (DFN de 6 pines) en su lugar
```

**Estado:** confirmado experimentalmente.

> [!tip] DFN-6L vs Flip-chip
> Un **DFN-6L** (Dual Flat No-leads, 6 pines) es significativamente mas accesible para trabajo que un **flip-chip** (bonded directamente boca abajo). Los DFN tienen contactos accesibles en los bordes, permitiendo soldering y probing directamente.

---

### 3.4 HID Signo Reader - puerto serial/debug

#### Caso practico: analisis del puerto serial/debug en lectores HID Signo

**Contexto:** Investigacion colaborativa de comunidad orientada a determinar el pinout del puerto serial/debug en lectores **HID Signo**, a partir del modulo USB-UART asociado (Linq Provisioning Tool).

**Observaciones sobre el modulo USB-UART (Linq Provisioning Tool):**

| Aspecto | Detalle |
| -------------------------- | ---------------------------------------------------------------- |
| Chip | **FT230X** (FTDI) |
| Funcion | USB a UART + alimentacion del lector |
| Deteccion | El modulo detecta si el lector esta conectado o no |
| Voltaje detectado | **10.5V** (inesperado, no 12V) |
| Pins con voltaje conectado | Mapeados durante el analisis (ver material visual pendiente) |
| Pins sin lector | Algunos pins mantienen voltaje incluso sin lector conectado |
| Documentacion | HID indica "no conectar el modulo con el lector alimentado externamente" |

> [!warning] Voltaje 10.5V
> Durante el analisis se observo un rail de 10.5V, inusual frente a los 12V esperados. Hipotesis planteadas:
> - Generacion interna por step-up desde 5V
> - Conexion indirecta al rail de 12V del terminal block mediante un circuito de proteccion
> - Alimentacion generada dentro del lector y exportada hacia afuera
> **Estado:** hipotesis tecnica, pendiente de validar.

**Sintomas de un modulo quemado documentados en el caso:**

```
Sintoma:
- El modulo se calienta mucho al conectarlo a un lector
- El lector cicla de power cada pocos segundos
- Probablemente un polyfuse se dispara por sobrecorriente
- Al enfriarse, el ciclo se repite
- Conectado solo por USB (sin lector): NO se calienta

Hipotesis:
- Hay deteccion de "estoy conectado a un lector"
- Solo cuando detecta el lector se activa la parte danada del circuito
- El rail de 10.5V podria estar involucrado
```

**Estado de la investigacion:**
- Pendiente mapear pines con voltaje en el lado del lector
- Se documentaron fotografias del PCB del modulo en diferentes iluminaciones para tracing de pistas (ver material visual pendiente)
- En el caso se disponia de un modulo danado, lo que permitia pruebas destructivas para mapear pistas, verificar componentes y validar la hipotesis de fallo
- **Estado:** investigacion en curso, observada en comunidad.

**Disponibilidad:** Se ha reportado que estos modulos son extremadamente dificiles de conseguir en Europa.

---

## 4. Quimica y seguridad

### 4.1 Sustancias quimicas mencionadas

| Sustancia | Formula | Uso mencionado | Peligrosidad |
| ----------- | -------- | -------------------------------------- | ------------ |
| Acetona | (CH3)2CO | Disolver epoxy/encapsulado | Baja |
| Acido nitrico | HNO3 | Depotting avanzado | Alta |
| Acido sulfurico | H2SO4 | Depotting avanzado | Alta |
| Nitrogeno liquido | LN2 | Enfriamiento / decapping | Alta |

> [!warning] Advertencia de seguridad quimica
> Se insiste en la responsabilidad con la gestion de residuos quimicos y el uso de equipo de proteccion personal adecuado.
> En un caso practico se reporto que conseguir HNO3, H2SO4 y LN2 no fue el mayor problema; el principal desafio fue el **aparataje** (equipos de laboratorio para manejarlos con seguridad).

---

### 4.2 Equipos de proteccion personal (EPP)

> [!danger] Obligatorio para cualquier operacion de depotting

| EPP | Cuando usarlo |
| ------------------------- | ------------------------------------------- |
| Guantes de nitrilo | Siempre con acetona y quimicos |
| Lentes de seguridad | Siempre |
| Ventilacion adecuada | Acetona, acidos, cualquier quimico |
| Traje de proteccion | Cuando se usan acidos fuertes |
| Mascara/respirador | Espacios cerrados con vapores quimicos |

> [!warning] Leccion aprendida: percepcion externa
> Se ha reportado que los vecinos pueden alertarse por actividades que parecen sospechosas (p.ej. usar traje de proteccion completo al aire libre). Conviene elegir un espacio de trabajo adecuado.

> [!tip] Leccion aprendida: gestion de residuos
> En un caso practico, la empresa local de gestion de residuos quimicos se confundio ante una recogida programada en una direccion residencial; hicieron falta varios correos y una llamada telefonica para confirmar que la direccion era correcta. Conviene planificar la gestion de residuos con anticipacion.

---

### 4.3 Gestion de residuos quimicos

> [!warning] Regla critica
> Se ha enfatizado que el mayor problema del depotting quimico es la gestion de residuos.
> Nunca verter quimicos por el desague. Siempre contactar una empresa de gestion de residuos quimicos autorizada.

---

## 5. Teoria de antenas RFID

### Resumen de conceptos discutidos

| Concepto | Detalle |
| --------------------------- | ------------------------------------------------------------------------ |
| LF (125-134 kHz) | Induccion magnetica, antena tipo bobina |
| HF (13.56 MHz) | Induccion, antena tipo bobina - incluye DESFire, MIFARE, NFC |
| Loop cerrado | La antena DEBE ser un loop cerrado para que funcione la induccion |
| Tamano de bobina | Debe ser correcto para el chip especifico (impedance matching) |
| Alineacion de la bobina | Cada espira trabaja con las demas para generar potencia suficiente |
| Variabilidad de diseno | Tamano y forma varian segun el diseno, tuneado al chip |

> [!info] DESFire es HF
> DESFire es HF: si se intenta leer con LF no se obtiene respuesta. Verificado experimentalmente en el caso practico de extraccion de chip DESFire.

> [!tip] Chip extraido funcional
> Se ha documentado experimentalmente que un chip DESFire extraido de una tarjeta puede funcionar sin la forma original de tarjeta; basta con mantener la antena en loop y aproximada al lector.

---

## 6. Lecciones aprendidas y mejores practicas

### Lecciones aprendidas: soldering en componentes pequenos

> [!warning] Lecciones criticas de soldering en componentes pequenos

1. **No poner estres en los pads de contacto** - se rompen facilmente
2. **Disponer de flux y soldadura de mejor calidad** - en un caso reportado no se contaba con los adecuados
3. **Mejores opciones de magnificacion** - los componentes son extremadamente pequenos

---

## 7. Troubleshooting

### Problemas y soluciones documentados

| #   | Problema                                         | Solucion                                                                                                                                     |     |
| --- | ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------- | --- |
| 1   | Epoxy no se disuelve con acetona                 | El tipo de epoxy/filler varia. Probar combinacion de acetona + calor IR. Algunos epoxys requieren metodos mecanicos o quimicos mas agresivos |     |
| 2   | Epoxy retiene demasiado calor con IR             | Controlar temperatura cuidadosamente. El epoxy actua como acumulador termico. Trabajar por intervalos cortos                                 |     |
| 3   | Soldadura se derrite durante depotting con calor | Reducir temperatura. Usar precalentamiento gradual en vez de calor directo alto                                                              |     |
| 4   | Dificil trabajar con luz IR encendida            | Usar precalentamiento IR, luego apagar y trabajar con herramientas manuales o aire caliente                                                  |     |
| 5   | Tarjeta "Secure" no se derrite                   | Hipotesis de comunidad: algunas tarjetas seguras podrian resistir la acetona. En un caso practico la tarjeta DESFire SI se pelo con acetona  |     |
| 6   | Chip DESFire no lee con LF                       | DESFire es HF (13.56 MHz). Usar lector/antena HF. LF no funcionara nunca                                                                     |     |
| 7   | Antena rota despues de extraer chip              | La antena debe ser un loop cerrado con tamano y alineacion correctos. Cualquier antena improvisada sera sub-optima                           |     |
| 8   | Pads de contacto se rompen                       | No aplicar estres mecanico en pads. Son fragiles y se desprenden facilmente                                                                  |     |
| 9   | Componentes demasiado pequenos para trabajar     | Usar mejor magnificacion (microscopio, lupa de alta potencia)                                                                                |     |
| 10  | Resultados de soldering pobres                   | Invertir en flux de calidad y soldadura apropiada para el tamano de componente                                                               |     |
| 11  | Modulo HID Linq USB-UART se quema                | El modulo se calienta solo cuando conectado a lector. Posible cortocircuito interno en rail de alimentacion. Polyfuse cicla por sobrecorriente |     |
| 12  | Dificultad conseguir modulos HID en Europa       | Alternativa: mapear pines manualmente y construir adaptador UART propio                                                                      |     |
| 13  | Epoxy muy duro no responde a agua hirviendo      | Metodo alternativo: acetona en frasco sellado por mas tiempo, o cuchillo ultrasonico                                                         |     |
| 14  | Vecinos alarmados por actividades quimicas       | Usar espacio adecuado (garage, taller), PPE apropiado, y explicar a vecinos si es necesario                                                  |     |
| 15  | Empresa de residuos rechaza pickup residencial   | Insistir y explicar la naturaleza de los residuos. En un caso reportado hicieron falta varios correos y una llamada                          |     |

---

## 8. Recursos y referencias

### Charlas y documentos

| Recurso | Autor/Formato | Tema |
| ----------------------------------------------------------------------- | ------------------- | --------------------------------------------- |
| [Estacion IR 3-en-1 (video YouTube)](https://www.youtube.com/watch?v=bnG-pmIoVVo) | Video demo | Estacion de soldadura IR recomendada |
| Guia Adafruit sobre desmelter tarjetas con acetona (2012) | Adafruit | Tutorial basico para principiantes |
| "Hi-intensity deconstruction chronicles of a cryptographic heist" | Charla/Presentacion | Deconstruction + criptografia, especial para SAMs |

### Temas relacionados (crosslinks)

- [[Proxmark3 - Comandos y referencia]] - Comandos del \x00FW\x00
- [[RFID - Tipos de tarjetas y protocolos]] - LF vs HF, DESFire, MIFARE
- [[Hardware - Estaciones de soldadura IR]] - Equipamiento recomendado
- [[Hardware - Debug y serial interfaces]] - UART, JTAG, SWD
- [[Quimica - Seguridad en depotting]] - PPE, manejo de reactivos
- [[Antenas RFID - Teoria y practica]] - Diseno, impedance matching
- [[HID Signo - Teardown e investigacion]] - Investigacion en curso
- [[Chip-off techniques]] - Extraccion de chips de PCB
- [[Tamper evident research]] - IR laser, documento security

### Material visual pendiente

Las siguientes imagenes proceden de adjuntos privados de discusiones de comunidad y tienen alto valor tecnico, pero no pueden publicarse con su enlace original. Se conserva la descripcion tecnica de cada una; sustituir por fotografia propia, imagen autorizada o diagrama redibujado antes de publicar.

> [!todo] Imagen pendiente
> Foto del setup de la estacion IR usada para depotting termico. Sustituir por fotografia propia, imagen autorizada o diagrama redibujado antes de publicar.

> [!todo] Imagen pendiente
> Chip DESFire extraido por depotting (vista frontal), tras disolver el encapsulado de la tarjeta con acetona. Util para identificar el encapsulado/tamano del die. Sustituir por fotografia propia, imagen autorizada o diagrama redibujado antes de publicar.

> [!todo] Imagen pendiente
> Chip DESFire extraido por depotting (vistas de detalle, dos imagenes) mostrando contactos y union a la antena. Sustituir por fotografia propia, imagen autorizada o diagrama redibujado antes de publicar.

> [!todo] Imagen pendiente
> Esquema de pines de un tag NFC DFN-6L extraido por depotting. Documenta el pinout de un DFN de 6 pines. Sustituir por fotografia propia, imagen autorizada o diagrama redibujado antes de publicar.

> [!todo] Imagen pendiente
> Fotografias del DFN-6L extraido (dos imagenes) tras el depotting del tag NFC. Sustituir por fotografia propia, imagen autorizada o diagrama redibujado antes de publicar.

> [!todo] Imagen pendiente
> Lector RFID antes del depotting (estado original poteado), del caso del lector sin marca tratado con agua hirviendo. Sustituir por fotografia propia, imagen autorizada o diagrama redibujado antes de publicar.

> [!todo] Imagen pendiente
> Lector RFID despues del depotting, mostrando el PCB y componentes expuestos del mismo caso. Sustituir por fotografia propia, imagen autorizada o diagrama redibujado antes de publicar.

> [!todo] Imagen pendiente
> Mapeo de voltajes en el modulo USB-UART del lector HID Signo (dos imagenes), incluyendo el rail anomalo de 10.5V y los pins con tension. Alto valor para el analisis del puerto debug. Sustituir por fotografia propia, imagen autorizada o diagrama redibujado antes de publicar.

> [!todo] Imagen pendiente
> Conjunto de fotos del PCB del modulo HID Signo Provisioning Tool en distintas iluminaciones, para tracing de pistas. Sustituir por fotografia propia, imagen autorizada o diagrama redibujado antes de publicar.

> [!todo] Imagen pendiente
> Fotografias adicionales del modulo HID (dos imagenes) para el mapeo de pistas y componentes. Sustituir por fotografia propia, imagen autorizada o diagrama redibujado antes de publicar.

> [!todo] Imagen pendiente
> Diagrama anotado del pinout del modulo HID (imagen anotada, con version invertida). Documenta el mapeo de pines propuesto. Sustituir por fotografia propia, imagen autorizada o diagrama redibujado antes de publicar.

> [!todo] Imagen pendiente
> Pads de contacto rotos por estres mecanico durante soldering en componentes pequenos. Ilustra la leccion aprendida sobre la fragilidad de los pads. Sustituir por fotografia propia, imagen autorizada o diagrama redibujado antes de publicar.

---