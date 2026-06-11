---
title: "Control de acceso en ascensores"
aliases:
 - Elevator PACS
 - Ascensores RFID
 - Elevator Access Control
 - Control de Acceso Ascensores
tags:
 - RFID
 - PACS
 - elevator
 - Proxmark3
date: 2026-06-08
---

# Control de acceso en ascensores

> [!warning] Uso responsable
> Esta nota documenta investigación de seguridad, análisis técnico y modelos de amenaza sobre sistemas RFID/NFC/PACS. Úsala solo en laboratorio, hardware propio o entornos con autorización explícita. No debe aplicarse sobre sistemas ajenos, activos o en producción.

### Que es Vingcard

Sistema de cerraduras y control de acceso para hoteles que utiliza tarjetas de llave (RFID o mecanicas). En configuraciones modernas, el lector del ascensor lee la tarjeta del huesped y selecciona automaticamente el piso de su habitacion.

### Caso practico: Hotel con Seleccion Automatica de Piso

**Contexto:** caso reportado en discusiones de comunidad.

**Observaciones:**
- El ascensor del hotel selecciona automaticamente el piso al escanear la tarjeta de llave (keycard).
- Comportamiento poco habitual, observado por primera vez por quien lo reporto.
- El lector estaba ubicado dentro del ascensor.

#### Credenciales Detectadas

| Atributo        | Valor                                 |
| --------------- | ------------------------------------- |
| UID detectado   | `04-11-22-33-44-55-66` (scan de ejemplo) |
| Tipo            | Mifare (posible Ultralight EV1)       |
| Sistema         | Vingcard (corroborado en discusiones de comunidad) |
| Archivo taginfo | `.xml` y `.txt` exportados            |

> [!tip] Acceso al programador
> En discusiones de comunidad se ha observado que la cubierta de plastico negro del lector Vingcard se puede retirar, revelando un conector (plug) para el programador. Esto permite acceso directo al hardware para configuracion o auditoria.

### Vingcard Punchcards (Tarjetas Mecanicas)

Vingcard aun vende tarjetas mecanicas de plastico con perforaciones (punchcards) para sistemas de cerraduras legacy.

- **URL del producto:** `https://estore.vingcard.com/us/keycard-mech-grey-uncoded.html`

> [!warning] Seguridad de los punchcards
> En discusiones de comunidad se ha comentado que estos punchcards son tan seguros como la perforadora de papel mas cercana.
> Es **security through obscurity** (seguridad por oscuridad).

#### Como funcionan los punchcards Vingcard

1. La tarjeta de plastico se divide en dos mitades.
2. Una mitad se coloca en el interior de la cerradura como patron (pattern card).
3. La tarjeta del usuario debe coincidir con el patron para abrir.
4. Existen configuraciones comunes para ascensores, gimnasios, etc.
5. Para obtener un set codificado propio existe un **MOQ** (Minimum Order Quantity).
6. Los hoteles mantienen grandes carpetas (binders) con las configuraciones.

#### Preocupaciones de Seguridad

- **Riesgo:** Ex-huespedes pueden duplicar sus llaves.
- **Mitigacion:** Los hoteles pueden recodificar las cerraduras despues de cada estadia.
- **Limitacion:** Las configuraciones comunes (ascensores, gimnasio) son predecibles.

### Mobile Key

En un caso practico se reporto un hotel que ademas ofrecia un sistema de **mobile key** (llave movil via smartphone), junto a la tarjeta fisica. En ese caso el hotel no tenia lector dentro del ascensor, solo la tarjeta Mifare Ultralight EV1.

---

## Tecnologias de Credenciales Detectadas

| Tecnologia                | Sistema            | Uso                      |
| ------------------------- | ------------------ | ------------------------ |
| Mifare (bloque)           | Schindler Port     | Shared tenancy Australia |
| Mifare Ultralight EV1     | Vingcard (hotel)   | Keycard hotel + ascensor |
| Mifare Classic            | Vingcard (posible) | Keycard hotel            |
| Mobile Key (NFC telefono) | Vingcard           | Llave digital hotel      |
| Punchcard mecanico        | Vingcard Legacy    | Cerraduras mecanicas     |

> [!info] Sobre el UID `04-11-22-33-44-55-66`
> El prefijo `04` indica un fabricante **NXP Semiconductors**. La longitud de 7 bytes sugiere **Mifare Classic** o **Mifare Plus** en modo de compatibilidad. Este UID fue detectado con un escaneo taginfo estandar.

---

## Comandos Proxmark3 Relevantes

> [!tip] Preparacion
> Antes de interactuar con cualquier sistema de ascensor, asegurate de tener tu [[Proxmark3 - Guia de Inicio]] configurada con el \x00FW\x00 mas reciente.

### Deteccion e Identificacion

| Comando | Parametros | Descripcion |
|---------|-----------|-------------|
| `hf search` | ninguno | Busca automaticamente cualquier tag HF en el campo. Primer paso para identificar la tecnologia de una keycard de hotel o ascensor. |
| `hf mf info` | ninguno | Muestra informacion detallada de un tag Mifare Classic/Plus detectado. Permite identificar tipo, UID, version de fabrica. |
| `hf mfu info` | ninguno | Muestra informacion detallada de un tag Mifare Ultralight. Relevante para keycards Vingcard que usen Ultralight EV1. |
| `hf 14a info` | ninguno | Informacion basica de cualquier tag ISO 14443-A. Incluye UID, ATQA, SAK, tipo. |

### Lectura y Dump

| Comando | Parametros | Descripcion |
|---------|-----------|-------------|
| `hf mf autopwn` | ninguno | Ataque automatico completo a Mifare Classic. Descubre claves, dumpea todos los sectores. Util si la keycard del ascensor usa Mifare Classic. |
| `hf mf dump` | ninguno | Dumpea el contenido completo de un tag Mifare Classic usando claves ya conocidas. Genera archivo `.bin` y `.eml`. |
| `hf mfu dump` | `-k <key>` | Dumpea un tag Mifare Ultralight. Requiere clave de autenticacion si el tag esta protegido (3DES para EV1). |
| `hf mf nested` | `-a / -b`, `--blk <sector>`, `--key <key>` | Ataque nested para recuperar claves de Mifare Classic a partir de una clave conocida. |
| `hf mf hardnested` | `--blk <blk>`, `--key <key>` | Ataque hardnested para claves desconocidas. Mas lento pero funciona contra claves "unknown". |

### Simulacion y Clonacion

| Comando | Parametros | Descripcion |
|---------|-----------|-------------|
| `hf mf sim` | `-u <uid>` | Simula un tag Mifare Classic con el UID especificado. |
| `hf mfu sim` | ninguno | Simula un tag Mifare Ultralight. |
| `hf mf cload` | `-f <archivo>` | Carga un dump previo en la Proxmark3 para simulacion o clonacion. |
| `hf mf gen` | `-t <type>`, `-u <uid>` | Genera datos de tag Mifare para escritura en tarjeta en blanco. |

### Escritura

| Comando | Parametros | Descripcion |
|---------|-----------|-------------|
| `hf mf wrbl` | `--blk <bloque>`, `-k <key>`, `-d <datos>` | Escribe un bloque especifico en un tag Mifare Classic. |
| `hf mf restore` | `-f <archivo>` | Restaura un dump completo a una tarjeta Mifare en blanco. |
| `hf mfu wrbl` | `--blk <bloque>`, `-d <datos>` | Escribe un bloque en un tag Mifare Ultralight. |

### Analisis de Dump

| Comando | Parametros | Descripcion |
|---------|-----------|-------------|
| `hf mf view` | `-f <archivo>` | Visualiza el contenido de un archivo dump en formato legible. |
| `hf mf eview` | `-f <archivo>` | Visualiza un dump en formato extendido con claves y permisos de cada sector. |

---

## Troubleshooting

### Problemas Generales en Elevator PACS

| Problema | Causa Probable | Solucion |
|----------|---------------|----------|
| Tag no detectado en lector de ascensor | Antena de la Proxmark3 desalineada o tipo de tag incorrecto | Ejecutar `hf search` para identificar la tecnologia. Ajustar distancia y orientacion de la antena. |
| Dump incompleto o corrupto de keycard hotel | Claves de autenticacion desconocidas o sectors bloqueados | Usar `hf mf autopwn` para ataque automatico. Si falla, intentar `hf mf hardnested`. |
| No se puede leer bloque especifico (Schindler Port) | El bloque de configuracion puede usar claves diferentes al resto | Identificar que bloque usa el sistema con `hf mf info`. Probar claves por defecto del fabricante Schindler. |
| UID `04-11-22-33-44-55-66` no clonable | El sistema puede usar anti-tearing o validar mas alla del UID | Verificar si el sistema hace autenticacion completa. Intentar clonacion completa (todos los bloques) en vez de solo UID. |
| Tarjeta Vingcard Ultralight EV1 protegida | Proteccion 3DES activada en paginas de configuracion | Usar `hf mfu info` para verificar nivel de proteccion. Intentar `hf mfu dump` con la clave 3DES correcta. |
| Lectura intermitente en lector de ascensor | Interferencia electromagnetica del motor del ascensor | Alejar la Proxmark3 del motor. Usar antena sintonizada. Realizar multiples lecturas para confirmar. |
| Punchcard Vingcard desgastado | Uso prolongado de tarjeta mecanica | No aplica a RFID - es un sistema mecanico. Se necesita una nueva tarjeta codificada con el patron original. |

> [!warning] Consideraciones Legales
> La auditoria de sistemas de control de acceso de ascensores y hoteles sin autorizacion es ilegal en la mayoria de jurisdicciones. Estos comandos y tecnicas deben usarse unicamente en contextos de **pentest autorizado**, **investigacion de seguridad** o **propiedad propia**. Ver [[Legalidad y Etica en RFID]].

---

## Sistemas Historicos y Analogos

### Tarjetas de Pedido Farmaceutico (Fahrenberger / ABDA / Mini-Cards)

En discusiones de comunidad se ha compartido un sistema historico analogo que usa tarjetas perforadas para pedidos farmaceuticos:

| Atributo | Detalle |
|----------|---------|
| Nombres | Fahrenberger cards, mini-cards, ABDA cards |
| Uso | Pedidos de stock a centros de distribucion farmaceutica |
| Funcionamiento | Cada producto tenia una tarjeta codificada con perforaciones. Se insertaba en una maquina que leia el patron y enviaba el pedido automaticamente. |
| Colores | Azul para numeros, otros colores para productos farmaceuticos |
| Epoca | Pre-internet / Pre-digitalizacion de la cadena de suministro |

> [!info] Paralelismo con PACS
> Este sistema es conceptualmente identico a los punchcards Vingcard: un patron fisico que codifica permisos/informacion. La unica diferencia es la aplicacion (pedidos vs. acceso fisico). Ver [[Sistemas de Control Fisico Historicos]].

### Mantenimiento de Sistemas Legacy

En discusiones de comunidad se ha reportado la dificultad de mantener sistemas VingCard antiguos:

- Los repuestos hubo que buscarlos en **grupos de Facebook de cerrajeros locales**.
- La pieza se consiguio a traves de un cerrajero tradicional.
- El repuesto llego con polvo acumulado por almacenamiento prolongado, sintoma de stock muy antiguo.

> [!tip] Soporte para sistemas legacy
> Los sistemas VingCard mecanicos legacy ya no tienen soporte oficial activo. Los repuestos se encuentran en:
> - Grupos de cerrajeros en redes sociales
> - Vendedores especializados en hardware de segunda mano
> - [[Distribuidores de Hardware PACS Legacy]]

---

## Notas Adicionales

### Patrones de Seguridad Observados

1. **Security through obscurity:** Los punchcards mecanicos Vingcard dependen completamente de que el atacante no conozca el patron de perforacion. No hay criptografia ni mecanismo anti-duplicacion real.

2. **Integracion PACS:** Los sistemas de ascensor en Norteamerica y Australia se integran en el PACS general del edificio, lo que significa que comprometer el PACS principal puede dar acceso a los ascensores.

3. **Mifare como vector:** Schindler Port usa un bloque Mifare especifico para la configuracion de acceso. Si se puede leer/duplicar ese bloque, se puede clonar el acceso a pisos. Ver [[Ataques a Mifare Classic]].

4. **Validacion por piso:** Los sistemas hoteleros modernos (Vingcard) seleccionan automaticamente el piso, lo que significa que la informacion del piso autorizado esta codificada en la tarjeta. Analizar el dump con `hf mf view` puede revelar que bloque contiene esta informacion.

### Metodologia de Auditoria Autorizada para Elevator PACS

> [!warning] Uso responsable
> Esta metodologia aplica unicamente a un **pentest con consentimiento explicito por escrito del propietario del sistema** o a hardware/credenciales de tu propiedad. La caracterizacion de un sistema ajeno sin autorizacion es ilegal (ver Consideraciones Legales mas arriba).

En un encargo autorizado, el flujo de trabajo de caracterizacion se apoya en los comandos de lectura/analisis ya documentados arriba: identificacion de tecnologia (`hf search`, `hf 14a info`), informacion detallada del tag (`hf mf info` / `hf mfu info`), recuperacion de claves y volcado en el alcance pactado (`hf mf autopwn`, `hf mf dump`) y analisis de la estructura del dump (`hf mf view`). El objetivo del analisis es **documentar la postura de seguridad** —por ejemplo si la informacion de piso/nivel viaja sin proteger ni diversificar— y reportarla al cliente como hallazgo, no reproducir credenciales. La capacidad de duplicar el bloque de piso es precisamente la **debilidad a reportar**: indica que el control de acceso a pisos descansa en datos clonables en lugar de autenticacion criptografica.

---

## Referencias Externas

- **Vingcard Keycard Mecanica (tienda oficial):** [Vingcard Estore - Keycard Mech Grey Uncoded](https://estore.vingcard.com/us/keycard-mech-grey-uncoded.html)
- **Taginfo scan del caso hotel (scan de ejemplo):** export taginfo en formatos `.xml` / `.txt`, UID `04-11-22-33-44-55-66`.


---

