---
hide:
  - navigation
---

# UD2 · Auditoría y defensa de comunicaciones inalámbricas

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA2](../../guia/resultados-aprendizaje/ra2.md)** (*Ataca y defiende en entornos de prueba, comunicaciones inalámbricas consiguiendo acceso a redes para demostrar sus vulnerabilidades.*, **20 %** del módulo) cubriendo `CE2a`–`CE2g`.

---

## 1. Modos de tarjeta, cifrados Wi-Fi y otros sistemas inalámbricos (`CE2a`, `CE2b`, `CE2e`)

Auditar redes inalámbricas en laboratorio requiere dominar los modos de operación de las interfaces 802.11 (*Managed*, *Monitor*, *Master/AP*) y comprender las debilidades históricas de **WEP**, **WPA-TKIP**, **WPS** y **WPA2-PSK con claves débiles**, frente a la solidez de **WPA3-SAE** y **WPA3-Enterprise (802.1X/EAP-TLS)** con tramas de gestión protegidas (**802.11w / PMF**). También evaluamos riesgos en **Bluetooth/BLE**, **RFID/NFC** (p. ej. MIFARE Classic frente a DESFire AES) y enlaces IoT (Zigbee/LoRa).

<iframe class="anatomy-embed" src="../../assets/ud02/modos-cifrado-wifi.html" loading="lazy"></iframe>

## 2. Captura controlada, ejercicios Red/Blue Team e informe (`CE2c`, `CE2d`, `CE2f`, `CE2g`)

En un laboratorio con punto de acceso dedicado se realiza el ciclo completo **Equipo Rojo (Red Team)** —detección, captura de tráfico en `.pcapng` y demostración controlada de claves débiles o falta de PMF— frente a **Equipo Azul (Blue Team)** —detección de tramas de desautenticación y APs falsos (*Rogue AP / Evil Twin*), migración a WPA3/802.1X y redacción del informe de vulnerabilidades.

<iframe class="anatomy-embed" src="../../assets/ud02/red-blue-wireless-lab.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD2](../../ejercicios/ud02.md)
  - [Ejercicio 1 · Modos de interfaz, cifrados Wi-Fi y seguridad BLE/NFC](../../ejercicios/ud02.md#ej1-modos-cifrados-inalambricos) (`CE2a`, `CE2b`, `CE2e`)
  - [Ejercicio 2 · Detección, captura en laboratorio y prueba controlada](../../ejercicios/ud02.md#ej2-captura-laboratorio-wifi) (`CE2c`, `CE2d`)
  - [Ejercicio 3 · Ejercicio Red Team / Blue Team e informe inalámbrico](../../ejercicios/ud02.md#ej3-red-blue-informe-wifi) (`CE2f`, `CE2g`)
- **Manual complementario:** [Estructura profesional de un informe de pentesting (CVSS v4)](../../recursos/manuales/informe-pentesting.md)
- **Vídeo recomendado:** [UD2 · Auditoría y defensa de comunicaciones inalámbricas](../../recursos/videos.md#ud02-video)
