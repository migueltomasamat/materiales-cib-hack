---
hide:
  - navigation
---

# UD3 · Reconocimiento, ataques de red y explotación controlada

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA3](../../guia/resultados-aprendizaje/ra3.md)** (*Ataca y defiende en entornos de prueba, redes y sistemas consiguiendo acceso a información y sistemas de terceros.*, **20 %** del módulo) cubriendo `CE3a`–`CE3e`.

---

## 1. Reconocimiento pasivo y activo e inventario de superficie (`CE3a`, `CE3b`)

Antes de interactuar con la red objetivo se realiza **reconocimiento pasivo** (registros DNS, certificados, metadatos y fuentes públicas) seguido, dentro del alcance autorizado, de **reconocimiento activo** con **Nmap** (`-sS`, `-sV`, `-O`, scripts NSE) para construir el inventario completo de equipos, puertos, servicios, cuentas y posibles vulnerabilidades.

<iframe class="anatomy-embed" src="../../assets/ud03/reconocimiento-pasivo-activo.html" loading="lazy"></iframe>

## 2. Interceptación, ataques MITM y explotación controlada (`CE3c`, `CE3d`, `CE3e`)

En la red de laboratorio aislada se comprueba el riesgo real de los protocolos sin cifrar mediante análisis de tráfico (**Wireshark/tcpdump**), pruebas controladas de intermediario (**MITM**) y validación controlada de vulnerabilidades en máquinas de prácticas, contrastando cada vector con su defensa obligatoria (**Dynamic ARP Inspection**, **DHCP Snooping**, **TLS 1.3**, segmentación VLAN y parcheo).

<iframe class="anatomy-embed" src="../../assets/ud03/mitm-defensa-lan.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD3](../../ejercicios/ud03.md)
  - [Ejercicio 1 · Reconocimiento pasivo y creación de inventario activo con Nmap](../../ejercicios/ud03.md#ej1-reconocimiento-inventario) (`CE3a`, `CE3b`)
  - [Ejercicio 2 · Análisis de tráfico, demostración MITM en laboratorio y defensa L2](../../ejercicios/ud03.md#ej2-trafico-mitm-defensa) (`CE3c`, `CE3d`)
  - [Ejercicio 3 · Validación controlada de vulnerabilidad y verificación de parche](../../ejercicios/ud03.md#ej3-explotacion-controlada-parcheo) (`CE3e`)
- **Manual complementario:** [Entorno de laboratorio aislado para Hacking Ético](../../recursos/manuales/lab-aislado-pentesting.md)
- **Vídeo recomendado:** [UD3 · Reconocimiento, ataques de red y explotación controlada](../../recursos/videos.md#ud03-video)
