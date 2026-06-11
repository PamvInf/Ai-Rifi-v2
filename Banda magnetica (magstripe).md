---
title: "Banda magnetica (magstripe)"
aliases:
 - magstripe
 - magnetic stripe
 - banda magnetica
 - magnetic strip
 - tarjeta de banda magnetica
tags:
 - magstripe
 - magnetic-stripe
 - Proxmark3
date: 2026-06-08
---

# Banda magnetica (magstripe)

> [!warning] Uso responsable
> Esta nota documenta investigación defensiva sobre sistemas RFID/NFC, stored value, DRM y modelos de amenaza. No debe usarse para manipular saldos, evadir pagos, clonar credenciales de terceros ni obtener beneficio económico. Las pruebas deben realizarse solo con material propio, laboratorio o autorización explícita.

---

## Contexto General

Esta nota recopila informacion sobre **bandas magneticas** (magnetic stripes), tecnologias de tarjetas con banda magnetica y su interseccion con el ecosistema RFID/NFC.

> [!tip] Alcance de la nota
> Aunque la banda magnetica no es propiamente RFID, el alcance se amplio para incluir tecnologias que se cruzan con javacards, smart cards, codigos de barras y bandas magneticas. La razon: muchas tarjetas modernas ofrecen **multi-tecnologia** (magstripe + chip + NFC), por lo que el analisis integral requiere cubrir todas las capas.

---

## Alcance de Magstripe en Ecosistema RFID

La decision de incluir magstripe junto con RFID se justifica por multiples cruces tecnologicos:

| Tecnologia Cruzada | Relacion con Magstripe |
|---|---|
| **Javacards / Smart Cards** | Tarjetas bancarias que tienen chip + banda magnetica |
| **Tarjetas NFC/RFID** | Muchas tarjetas de transporte incluyen banda magnetica y NFC |
| **Codigos de barras** | Sistemas legacy que combinan barcode + magstripe |
| **PACS (Physical Access Control)** | Sistemas de control de acceso legacy con magstripe |

> [!info] Ampliacion de scope
> Se confirmo que un scope mas amplio es necesario porque al analizar una tarjeta con multiples tecnologias disponibles, es necesario considerar todas las capas: RFID, chip, banda magnetica y barcode.

---

## Casos de Uso Reales

### Arcades (Salones de Juego)

- Los **site codes** (codigos de sitio) en arcades a veces se codifican **exclusivamente** en uno de los tracks de la banda magnetica.
- Esto convierte la banda magnetica en el unico vector de autenticacion en esos sistemas.

### Hoteles

- Las llaves de hotel historicamente usan banda magnetica.
- Muchos hoteles aun mantienen sistemas legacy basados en magstripe.

### Transporte Publico

- Los tickets de transporte pueden contener:
 - **Datos del billete** (origen, destino, validez).
 - **Datos de recarga** de servicios de terceros.
- Ver [[#Situacion por Region y Transporte Publico]] para ejemplos detallados.

### PACS Legacy (Control de Acceso Fisico)

- Sistemas de control de acceso heredados que dependen de banda magnetica.
- Todavia ampliamente desplegados en infraestructura critica.

---

## Hardware - Lectura y Escritura de Banda Magnetica

### Cabezales de Cinta Magnetica (Tape Heads)

En un caso practico se reporto el uso de **cabezales de cinta viejos** (old tape heads) reaprovechados para experimentar con lectura/escritura de tickets de tren del Reino Unido.

> [!tip] Hardware basico para experimentacion
> Los cabezales de cassette/Grabacion analogicos pueden reutilizarse para leer bandas magneticas si se conectan a un circuito de amplificacion adecuado. No es la solucion profesional, pero es accesible para experimentacion.

### Lectores/Escritores Comerciales

| Dispositivo | Tipo | Notas |
|---|---|
| **MSR605X** | Lectura/Escritura USB | Estandar de facto para magstripe |
| **MSR606** | Lectura/Escritura USB | Version mejorada del MSR605 |
| **MAGTEK 21040** | Solo lectura | Comun en entornos POS |
| Cabezales de cassette | Experimental | Requiere circuito de amplificacion |

---

## Proxmark3 y Banda Magnetica

### Posibilidad de Integracion con Proxmark3

En discusiones de comunidad se ha sugerido que seria posible conectar un lector de banda magnetica al Proxmark3 (hardware nuevo), dependiendo de los puertos/GPIO disponibles. **Estado:** hipotesis tecnica / pendiente de validar.

> [!warning] Estado actual
> A fecha de la discusion (abril-mayo 2026), el \x00FW\x00 de Proxmark3 **no tiene soporte nativo** para banda magnetica. La integracion seria un proyecto de hardware adicional usando los pines GPIO disponibles.

### Puertos GPIO Relevantes

El Proxmark3 (version RDV4 y posteriores) expone pines GPIO que teoricamente podrian usarse para:

- Conectar un cabezal lector de magstripe.
- Implementar protocolo de lectura/escritura via SPI o I2C.
- Interfazar con un lector MSR externo.

> [!info] \x00FW\x00
> Para mas informacion sobre el firmware y capacidades del Proxmark3, ver [[\x00PM3IC\x00 Firmware]].

---

## Dumps y Ejemplos Reales

### Tickets SNCF (Francia)

En comunidad se ofrecio compartir material de analisis:
- **Dumps** de tickets SNCF y metro.
- **Ejemplares fisicos** de tickets para quien quisiera analizarlos.

> [!todo] Imagen pendiente
> Fotografia de un ticket SNCF con banda magnetica visible (adjunto privado de comunidad — sustituir por material propio o autorizado).

### Formato de Tickets Magstripe

Los tickets de banda magnetica generalmente usan **3 tracks** segun ISO/IEC 7811:

| Track | Densidad | Caracteres | Uso tipico |
|---|---|---|
| **Track 1** | 210 bpi | 79 caracteres alfanumericos | Nombre del titular, datos de la cuenta |
| **Track 2** | 75 bpi | 40 caracteres numericos | Numero de cuenta, fecha de expiracion |
| **Track 3** | 210 bpi | 107 caracteres numericos | Datos de transaccion, saldo |

---

## Situacion por Region y Transporte Publico

### Reino Unido (UK)

- En comunidad se ha mostrado interes en leer/escribir tickets de tren del Reino Unido.
- Se consulto un FOI (Freedom of Information request) sobre los datos almacenados en tickets de papel:
 - [[#Recursos Externos y Enlaces|FOI Request - UK Paper Tickets]]
- **Network Rail (NR)** planea eliminar los tickets con banda magnetica para **2029**.

> [!warning] Obsolescencia programada (UK)
> Los tickets de tren con banda magnetica en el Reino Unido tienen fecha de caducidad: **2029** como objetivo de eliminacion por parte de Network Rail. Esto reduce la ventana de investigacion.

### Francia - SNCF y Metro

- En comunidad se ha reportado que SNCF dejo de emitir tickets con banda magnetica, reemplazandolos con **tickets de papel con QR code**.
- Sin embargo, en un caso practico se describio una situacion anomala:
 - Estacion terminal fuera de Ile-de-France.
 - Trenes operados por la region IDF **fuera** de su region.
 - La estacion no esta dentro de Ile-de-France, por lo que **no aceptan Navigo**.
 - Resultado: aun se emiten **tickets con banda magnetica** en esa estacion.
 - Ademas, el usuario debe pagar de mas: ticket magnetico + recarga Navigo para el resto del trayecto.

> [!info] Situacion de fragmentacion en Francia
> Francia lleva mas de 20 anos prometiendo la generalizacion del Navigo en cada nuevo mandato municipal. La coexistencia de sistemas legacy (magstripe) con modernos (Navigo/NFC) genera ineficiencias y costes duplicados para los usuarios.

### General - Europa

- La tendencia general es la **migracion a NFC/QR** pero la transicion es desigual.
- Sistemas legacy con magstripe persisten en:
 - Estaciones fuera de las zonas principales.
 - Sistemas de recarga de terceros.
 - Infraestructura que no se ha actualizado.

---

## Investigacion Academica y Referencias

### Paper: Eavesdropping of Magnetic Secure Transmission

Se compartio un paper academico relevante:

| Campo | Detalle |
|---|---|
| **Titulo** | Eavesdropping of Magnetic Secure Transmission and a... |
| **Autores** | Choi, Lee |
| **URL** | `https://www.semanticscholar.org/paper/Eavesdropping-of-Magnetic-Secure-Transmission-and-a-Choi-Lee/ca0f6f4fa68c2a685b3217108ec88da78a9c7552` |
| **Plataforma** | Semantic Scholar |

> [!tip] Relevancia
> Este paper cubre la **intercepcion de transmisiones magneticas seguras** (MST - Magnetic Secure Transmission), la tecnologia usada por Samsung Pay para emular banda magnetica de forma inalambrica. Tiene implicaciones directas para la seguridad de sistemas basados en magstripe.

---

## Troubleshooting

### Problemas Identificados 

| Problema                                       | Contexto                                                        | Solucion / Recomendacion                                                                                                                       |
| ---------------------------------------------- | --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **Magstripe no es RFID**                       | Confusion sobre el scope                                        | El scope se amplio explicitamente para cubrir tecnologias cruzadas (javacards, smart cards, barcode, magstripe). Ver decision de la comunidad. |
| **Falta de herramientas nativas en Proxmark3** | No hay soporte directo para magstripe en \x00FW\x00             | Posible integracion via GPIO con lector externo (hipotesis tecnica de comunidad). Requiere desarrollo de hardware y firmware.                                     |
| **Obsolescencia de tickets fisicos**           | UK eliminando magstripe para 2029; SNCF migrando a QR           | Ventana de investigacion limitada. Recolectar dumps y muestras fisicas ahora.                                                                  |
| **Sistemas fragmentados en transporte**        | Francia: coexistencia Navigo/magstripe genera costes duplicados | La fragmentacion del sistema crea oportunidades de investigacion en multiples formatos simultaneamente.                                        |
| **Obtencion de dumps y muestras**              | Falta de datos para analisis                                    | En comunidad se ofrecio compartir dumps de SNCF y tickets fisicos.                                                                                         |
|                                                |                                                                 |                                                                                                                                                |

---

## Recursos Externos y Enlaces

### FOI Request - UK Paper Tickets

- **URL**: `https://www.whatdotheyknow.com/request/paper_tickets_and_data_stored_on`
- **Descripcion**: Freedom of Information request sobre los datos almacenados en tickets de papel (banda magnetica) en el sistema de trenes del Reino Unido.
- **Plataforma**: WhatDoTheyKnow.com (portal de FOI del UK)
- **Relevancia**: Define exactamente que datos se codifican en los tickets magneticos de tren UK.

### Paper - Eavesdropping MST

- **URL**: `https://www.semanticscholar.org/paper/Eavesdropping-of-Magnetic-Secure-Transmission-and-a-Choi-Lee/ca0f6f4fa68c2a685b3217108ec88da78a9c7552`
- **Autores**: Choi, Lee
- **Tema**: Intercepcion de transmisiones magneticas seguras (MST/Samsung Pay)

### Imagen de Referencia - Ticket SNCF

> [!todo] Imagen pendiente
> Fotografia de ticket SNCF con banda magnetica visible (adjunto privado de comunidad — sustituir por material propio o autorizado).

---

---

## Temas Relacionados (Crosslinks)

- [[\x00PM3IC\x00 Firmware]] - Firmware principal del Proxmark3
- [[HF Mifare]] - Analisis de tarjetas Mifare (coexisten con magstripe en tarjetas bancarias)
- [[LF HID]] - Control de acceso LF (alternativa a magstripe en PACS)
- [[NFC y Transporte Publico]] - Migracion de magstripe a NFC en transporte
- [[ISO 7811]] - Estandar de banda magnetica en tarjetas
- [[Samsung Pay MST]] - Emulacion inalambrica de banda magnetica

---

> [!warning] Disclaimer Legal
> La informacion aqui documentada es para fines educativos y de investigacion en seguridad. La clonacion o manipulacion no autorizada de tarjetas de banda magnetica es ilegal en la mayoria de jurisdicciones. Utilice esta informacion de manera etica y dentro del marco legal aplicable.