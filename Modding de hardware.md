---
title: "Modding de hardware"
aliases:
 - PM3 Modding
 - Hardware Modding
 - Proxmark3 Modificaciones
tags:
 - modding
 - hardware
 - Proxmark3
date: 2026-06-08
---

# Modding de hardware

| Box con imanes (V4) | Comunidad | Con insert para organizar antenas y herramientas |

### 8.2 Case Transparente (SLA)

En discusiones de comunidad se ha documentado la fabricacion de un case transparente usando resina SLA tipo ABS.

- Usar resina "ABS-like" para flexibilidad
- No lavar el print antes de curar para mayor transparencia
- Pulir para eliminar micro-rayas
- Imprimir a 0.2mm layer height, 20% infill

### 8.3 Recomendaciones de Impresion

- Nozzle 0.4mm para mejores resultados (0.6mm puede causar problemas con perimeters)
- Si hay layer shifting en los puertos USB, ajustar el generador de perimetros (Arachne -> Classic) o forzar 2 perimetros
- Escalar +5-7% si el ajuste es muy tight
- El boton reset requiere acceso; algunos cases no lo tienen

---

## 9. Mod NFC LED Indicator

### 9.1 Overview

Mod popularizado por **doegox**: pegar un **LED NFC nail art** en la antena HF del PM3 para obtener indicacion visual pasiva del campo HF.

- Indica cuando el campo HF esta activo (tanto de readers externos como del propio PM3)
- Permite detectar bugs como campo HF que permanece encendido
- Barato y facil de instalar
- Pequeno agujero en el case para ver el LED

> [!tip] Donde Comprar
> Buscar "NFC nail art LED" en AliExpress. Disponibles en multiples colores. Costo minimo. Excelente regalo para conferencias de seguridad.

---

## 10. Mod Smartcard (SAM/ISO7816)

### 10.1 SAM en RDV4

- El slot SAM del RDV4 soporta principalmente **PICOPASS/iClass** (no SEOS)
- Para insertar SAM: levantar la barra metalica con destornillador fino y empujar suavemente
- Los SAM plasticos blancos (HID) se doblan un poco para entrar
- Alternativa: insertar al reves cortando las pestanas de fijacion (mod documentado en comunidad)

> [!warning] Solo PICOPASS
> El unico soporte SAM en el firmware PM3 es para PICOPASS. No hay soporte para SE o SEOS via SAM.

### 10.2 SAM en PM3 Easy

Agregar soporte ISO7816 al PM3 Easy requiere:
- Soldar a pines del MCU para UART/RST del SAM
- Dificil en variantes con MCU QFN (pines inaccesibles)
- Mas viable con MCU QFP

Usuario **wh201906** logro comunicacion ISO7816 en PM3 Easy:

```bash
smart info # Ver info de tarjeta smart
```

### 10.3 Debugging del Modulo SIM

El chip N76E003 del modulo SIM tiene:
- RST conectado al MCU del PM3 (resetea constantemente)
- OCDDA/Tx en pin compartido con UART
- Security Lock no necesario para modulos DIY
- Para debugging: remover RST del PM3 y conectar al debug probe

---

## 11. Antenas Personalizadas y Bobinado

### 11.1 Calculadora de Inductancia

En discusiones de comunidad se ha compartido un script Python para calcular inductancia, capacitancia y resistencia de damping para bobinas LF:
- Archivo: `coil.py` (compartido en comunidad)
- Basado en condiciones ideales; resultados pueden variar

### 11.2 Antenas para Anillos NFC

En discusiones de comunidad se ha experimentado extensivamente con antenas para anillos NFC, con los siguientes hallazgos:

| Variable | Hallazgo |
|----------|----------|
| Nucleo de aluminio | No funciona en absoluto (permeabilidad relativa baja) |
| Nucleo de plastico | Funciona, ~45mm a 12 vueltas |
| Alambre grueso | Mejor rango que alambre fino |
| 1 vuelta de diferencia | Cambia frecuencia de resonancia en >0.5MHz |
| Dedo dentro del anillo | Baja frecuencia ~0.1-0.2MHz (capacitancia parastica corporal) |

> [!tip] Sintonizacion con VNA
> Usar un **NanoVNA** para sintonizar la antena:
> 1. Configurar rango 13-15 MHz
> 2. Conectar sonda de campo al VNA
> 3. Buscar pico de resonancia
> 4. Ajustar vueltas hasta que el pico este en ~13.56MHz

### 11.3 Antenas para Chameleon Ultra/Lite

Se puede agregar una antena externa al Chameleon Ultra/Lite para mejorar rendimiento:
- Los componentes negros en el PCB son jumpers 0R (removibles)
- Antena de hilo abierto funciona (parasitic capacitance cierra el circuito)
- Mejora significativa en sniffing cuando se combina con PM3

### 11.4 Antena HF Externa para Lectores con Ranura

Para readers tipo "slot" donde no cabe el PM3:
- Extraer antena de tag muerto
- Conectar al PM3 mediante cable corto
- Mantener el cable lo mas corto posible
- Sintonizar la antena al reader especifico

---

## 12. Variantes de PM3 Easy y Clones

### 12.1 Diferencias Entre Revisiones

| Caracteristica | Old Style | New Style | Otros Clones |
|---------------|-----------|-----------|-------------|
| Tamano PCB | 85.6x54mm | 88x56mm | Variable |
| MCU | QFP | QFN | Ambos |
| Flash SPI | No (requiere mod) | A veces incluida | A veces incluida |
| USB lateral con datos | Algunos | Algunos | Variable |
| Antena HF en | Placa principal | Placa principal | A veces en placa intermedia |
| Segundo USB | Solo poder | Solo poder | A veces con datos |

### 12.2 PM3 SE (Special Edition)

- Basado en perfil RDV4
- BT + Bateria integrados
- Antenas intercambiables (pero **no compatibles con RDV4**)
- Sin cover de antena de fabrica
- Firmware RDV4 funciona pero muestra "device/fw mismatch"

### 12.3 PM3 X

- Basado en perfil Easy
- BT + Bateria + Flash SPI integrados
- USB-C lateral
- Firmware RDV4 funciona con timeouts por BT

### 12.4 PM3 MAX

- Variante con antenas integradas en case
- Flash soldada (puede ser W25Q16)
- Mas grande que el Easy estandar

### 12.5 Chips Line Driver (HC244 vs HCT244)

Algunas variantes del PM3 Easy usan chips **HC244** y otras **HCT244**. La diferencia:

| Tipo | Voltaje de umbral | Compatibilidad 3.3V |
|------|-------------------|---------------------|
| HC244 | CMOS levels (Vcc/2) | No compatible con 3.3V del ARM |
| HCT244 | TTL levels (1.4V) | Compatible con 3.3V del ARM |

> [!warning] LF Emulation y Line Drivers
> Si tienes problemas con LF emulation, verificar si tu PM3 Easy usa HC244 o HCT244. El HCT244 tiene tiempos de transicion mas rapidos y mejor compatibilidad con los niveles de 3.3V del MCU ARM. Los chips estan ubicados debajo del FPGA, en el lado derecho de la placa.

---

## 13. Herramientas de Soldering Recomendadas

### 13.1 Estaciones de Soldering

| Herramienta | Precio | Potencia | Recomendacion |
|------------|--------|----------|---------------|
| Pinecil V2 | ~$30 | 120W (USB-PD) | Mejor relacion calidad/precio |
| TS100 | ~$40 | 50W | Clasico, confiable |
| TS101 | ~$50 | 65W | Evolucion del TS100, USB-C PD + DC |
| Hakko FX888D | ~$120 | 70W | Referencia profesional |
| Metcal | >$200 | Variable | Para trabajos con mucho disipador |

> [!tip] Caracteristicas Clave
> 1. **Temperatura controlada**: esencial para no daniel componentes
> 2. **Potencia suficiente**: para mantener temperatura en planos de cobre grandes
> 3. **Punta fina**: tipo JL02 o similar para trabajo SMD
> 4. **Soldar 60/40 rosin core**: 0.38mm ideal para SMD. NUNCA usar soldar para plomeria (flux corrosivo)

### 13.2 Material Consumible

- Soldar: LOCTITE Multicore 370 SN80 5C 0.38mm (con plomo) o equivalente
- Flux: no-clean flux, obligatorio para SMD
- Alambre esmaltado: 0.10mm para mods de flash/BT
- Cinta Kapton: para aislar y proteger
- Wire wrapping / Kynar wire: alternativa para soldaduras finas

---

## 14. Troubleshooting

### 14.1 Tabla de Problemas y Soluciones

| Problema                                                 | Solucion                                                                                                                                     |
| -------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Flash SPI no detectada (todos 0x00 o 0xFF en `mem info`) | Verificar soldadura, especialmente pin CS. Verificar WP/HOLD conectados a 3.3V. Verificar que SPI_CLK tiene actividad con analizador logico. |
| Flash SPI detectada pero no escribe datos                | Cambiar chip flash (algunos chips falsos o danielados). Verificar que `PLATFORM_DEFS = -DWITH_FLASH` esta en `Makefile.platform`.            |
| BT no funciona en RDV2                                   | Los pines seriales PA21/PA22 ya estan ocupados por muxsel. BT es incompatible con RDV2. Usar PM3 Easy en su lugar.                           |
| BT muy lento / timeouts                                  | Incrementar timeout con `hw timeout -m 500`. BT Classico es inherentemente lento. Considerar WiFi (ESP32 UDP).                               |
| LF emulation no funciona en PM3 Easy                     | Reemplazar resistor R23 (junto al FPGA) con **100K-200K 0603**. El resistor original puede estar abierto.                                    |
| LF emulation inestable                                   | Verificar si la placa usa HC244 (no compatible 3.3V) vs HCT244. Reemplazar R23 con 100K.                                                     |
| Puerto USB roto (pads arrancados)                        | Verificar si el segundo USB tiene datos. Trazar D+/D- hasta resistores "270". Soldar bypass wires.                                           |
| Cable FPC del BlueShark roto                             | Reemplazar con FPC 14-pin, 0.5mm pitch, 30mm, tipo A/forward. Disponible en AliExpress.                                                      |
| BlueShark no se abre                                     | El case es de vidrio. Se debe romper con cuidado para acceder al PCB.                                                                        |
| RDV4 signature fail en clones                            | Flash firmware como `PM3GENERIC` con `PLATFORM_EXTRAS=BTADDON WITH_FLASH` en lugar de `PM3RDV4`.                                             |
| ESP32 USB2UDP no conecta                                 | Verificar que el cliente PM3 sea v4.17511+. Verificar tipo de cable/adaptador USB (algunos no mapean D+/D- correctamente).                   |
| SPIFFS boot lento con flash grande                       | Comentar `rdv40_spiffs_check()` o usar PR #2022 del cliente que optimiza la inicializacion.                                                  |
| Firmware no cabe en MCU 256KB                            | El AT91SAM7S256 tiene 256KB internos. La flash externa NO resuelve esto. Comprar version 512KB o deshabilitar features al compilar.          |
| `autopwn` crashea ESP32                                  | Fixed en commit `487d11ada0`. Actualizar firmware del ESP32 desde el repo.                                                                   |
| HM-10 BLE: "packet OLD frame payload too short"          | Incrementar timeout BLE. BLE es significativamente mas lento que USB/BT.                                                                     |
| Magic card no abre puerta pero si en otro reader         | Antena del keyfob demasiado pequena o desintonizada para ese reader especifico. Probar con card size.                                        |

### 14.2 Diagnostico de Flash SPI

Secuencia de diagnostico recomendada:

1. `mem info` - verificar que ID no sea todo 0s o Fs
2. `mem spiffs info` - verificar filesystem
3. `mem load -f test.bin -o 262015` - intentar escribir
4. Analizador logico en pines SPI - verificar actividad de CLK, CS, MOSI, MISO
5. Si no hay actividad en CLK: problema de software (habilitar `WITH_FLASH` en Makefile)
6. Si hay actividad pero no responde: problema de hardware (soldadura, chip danielado)

### 14.3 Procedimiento para Flash Mod Fallido

1. Verificar soldadura con multimetro (continuidad en todos los pines)
2. Compilar firmware limpio: `make clean && make`
3. Usar [PM3-firmware-builder](https://github.com/wh201906/PM3-firmware-builder) con GitHub Actions para entorno limpio
4. Si aun falla: reemplazar chip flash (algunos chips pueden ser defectuosos)
5. Probar sin modificar `flashmem.h` (usar WINBOND_DEVID original primero)

---

## 15. Comandos de Referencia Proxmark3

### 15.1 Comandos de Hardware y Flash

| Comando | Parametros | Descripcion |
|---------|-----------|-------------|
| `hw version` | - | Muestra version de firmware y hardware |
| `hw status` | - | Estado completo del hardware |
| `hw tune` | - | Sintoniza antenas LF y HF, muestra voltajes |
| `hw timeout` | `-m <ms>` | Ajusta timeout de comunicacion |
| `mem info` | - | Informacion de flash SPI |
| `mem spiffs info` | - | Info del filesystem SPIFFS |
| `mem spiffs tree` | - | Arbol de archivos en SPIFFS |
| `mem spiffs check` | - | Verifica integridad de SPIFFS |
| `mem load` | `-f <file> -o <offset>` | Carga archivo a flash |
| `mem wipe` | - | Borra toda la flash |
| `usart tx` | `-d "texto"` | Envia texto por UART (debug BT/FPC) |

### 15.2 Comandos de Verificacion Post-Mod

| Comando | Verifica |
|---------|----------|
| `hw version` | MCU detectado (256K vs 512K) |
| `hw tune` | Voltajes de antena LF (~30V) y HF (~8V) |
| `mem info` | Flash SPI detectada y su tamano |
| `script run init_rdv4` | Inicializa diccionarios en flash |
| `hw status` | Estado general: flash, smartcard, BT |

### 15.3 Comandos de Conexion Remota

| Comando | Descripcion |
|---------|-------------|
| `proxmark3 udp:192.168.4.1:18888` | Conexion UDP via ESP32 |
| `proxmark3 tcp:192.168.4.1:18888` | Conexion TCP via ESP32 |
| `proxmark3 /dev/rfcomm0` | Conexion Bluetooth serial |
| `pm3 -p udp:192.168.4.1` | Via script pm3 |

### 15.4 Variables de Compilacion

| Variable | Ubicacion | Descripcion |
|----------|-----------|-------------|
| `PLATFORM=PM3GENERIC` | Makefile.platform | Target generico para PM3 Easy |
| `PLATFORM=PM3RDV4` | Makefile.platform | Target para RDV4 oficial |
| `PLATFORM_EXTRAS=BTADDON` | Makefile.platform | Habilita soporte Bluetooth |
| `PLATFORM_DEFS=-DWITH_FLASH` | Makefile.platform | Habilita soporte flash SPI |
| `STANDALONE=LF_SAMYRUN` | Makefile.platform | Modo standalone |
| `WINBOND_DEVID` | armsrc/flashmem.h | ID del chip flash |

---

## 16. Recursos y Links Externos

### 16.1 Repositorios GitHub

| Repositorio | Descripcion |
|-------------|-------------|
| [wh201906/PM3-Modding](https://github.com/wh201906/PM3-Modding) | Flash mod, USB2TCP, USB2UDP, ISO7816 mods |
| [augustozanellato/PM3Easy_BatteryBoard](https://github.com/augustozanellato/PM3Easy_BatteryBoard) | PCB de bateria open source para PM3 Easy |
| [wh201906/PM3-firmware-builder](https://github.com/wh201906/PM3-firmware-builder) | Builder de firmware via GitHub Actions |
| [hexan86/PocketNinja](https://github.com/hexan86/PocketNinja) | Raspberry Pi Zero W + PM3 portable |
| [proxmark3-ext_flash_notes](https://github.com/RfidResearchGroup/proxmark3/blob/master/doc/ext_flash_notes.md) | Notas oficiales sobre flash externa |

### 16.2 Carcasas 3D

- [Thingiverse: Proxmark3](https://www.thingiverse.com/search?q=proxmark&type=things&sort=relevant)
- [Printables: Proxmark3 Easy](https://www.printables.com/de/model/340077-proxmark3-easy-slim-case)
- [Cults3D: Signet Ring RFID](https://cults3d.com/en/3d-model/jewelry/rfid-hacking-signet-ring)

### 16.3 Documentacion Tecnica

- [Bluetooth Manual](https://github.com/RfidResearchGroup/proxmark3/blob/master/doc/bt_manual_v10.md)
- [Termux Notes](https://github.com/RfidResearchGroup/proxmark3/blob/master/doc/termux_notes.md)
- [Antennas Wiki](https://github.com/Proxmark/proxmark3/wiki/antennas)
- [Compilation Instructions](https://github.com/RfidResearchGroup/proxmark3/blob/master/doc/md/Use_of_Proxmark/0_Compilation-Instructions.md)
- [icopy-x Schematic](https://github.com/Nikola-Lab/icopy_hw_main_pcb/blob/main/SCH/ICOPY-X_V1.5.pdf)

### 16.4 Componentes

| Componente | Proveedor | Link/Uso |
|-----------|-----------|----------|
| HC-06 BT Module | AliExpress | Mod Bluetooth |
| W25Q64JV (Flash) | Mouser | Mod Flash 8MB |
| TP4056 (Charger) | AliExpress | Mod Bateria |
| FPC 14-pin 0.5mm | [AliExpress](https://www.aliexpress.com/item/1005001935872949.html) | Repuesto BlueShark |
| AVX Connector | [Mouser](https://www.mouser.fr/ProductDetail/AVX/009176002032006) | ESP-RFID-Tool |
| NFC Nail LED | AliExpress | Indicador de campo HF |
| Pinecil V2 | pine64.com | Soldering iron recomendado |

### 16.5 Proveedores de Componentes Electronicos

| Proveedor | Especialidad | URL |
|-----------|-------------|-----|
| LCSC | Componentes generales, envio economico | lcsc.com |
| Mouser | Componentes de marca, stock confiable | mouser.com |
| DigiKey | Componentes de marca, amplio catalogo | digikey.com |
| AliExpress | Modulos, cables, conectores economicos | aliexpress.com |

---

> [!info] Nota sobre Fechas
> Este documento sintetiza conversaciones desde septiembre 2020 hasta junio 2026. La informacion tecnica puede haber evolucionado. Siempre verificar con las ultimas versiones del \x00FW\x00 y los repositorios mencionados.

> [!tip] Contribuciones Clave
> Los mods mas significativos documentados en este archivo fueron desarrollados por **wh201906** (ESP32 bridge, flash mod con schematic), **un investigador** (battery board open source), y otros miembros de la comunidad (BT mod, NFC LED, antenas, laser etching, cases, antenas experimentales).

---

**Crosslinks**: [[Proxmark3]] [[RFID]] [[NFC]] [[Mifare]] [[iClass]] [[Hacking Hardware]] [[Soldering]] [[ESP32]] [[Bluetooth]]