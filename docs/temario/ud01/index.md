---
hide:
  - navigation
---

# UD1 · Fundamentos del hacking ético, marco legal y vulnerabilidades

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA1](../../guia/resultados-aprendizaje/ra1.md)** (*Determina herramientas de monitorización para detectar vulnerabilidades aplicando técnicas de hacking ético.*, **20 %** del módulo) cubriendo `CE1a`–`CE1i`.

---

## 1. Terminología, marco ético-legal, alcance y triada de seguridad (`CE1a`–`CE1d`)

El **hacking ético** aplica metodologías ofensivas (**PTES**, **OWASP WSTG**, **OSSTMM**) bajo **autorización expresa por escrito** y unas **Reglas de Compromiso (*Rules of Engagement*)** precisas para descubrir y remediar fallos antes de que sean explotados por adversarios. Toda valoración se apoya en los pilares esenciales de **Confidencialidad, Integridad, Disponibilidad y Autenticidad**.

<iframe class="anatomy-embed" src="../../assets/ud01/fases-pentesting-legal.html" loading="lazy"></iframe>

## 2. Fases de un ataque, vulnerabilidades y herramientas de monitorización (`CE1e`–`CE1i`)

Comprender las fases típicas de intrusión (*Reconocimiento → Escaneo → Acceso inicial → Escalado/Persistencia → Exfiltración*) y la taxonomía de vulnerabilidades (**CVE / CWE / CVSS**) permite seleccionar las herramientas de monitorización y gestión de vulnerabilidades más adecuadas a cada organización (desde **OpenVAS/Wazuh/Trivy** en pymes hasta plataformas empresariales integradas).

<iframe class="anatomy-embed" src="../../assets/ud01/vulnerabilidades-monitorizacion.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD1](../../ejercicios/ud01.md)
  - [Ejercicio 1 · Terminología, marco legal y documento de alcance (RoE)](../../ejercicios/ud01.md#ej1-alcance-marco-legal) (`CE1a`, `CE1b`, `CE1c`, `CE1d`)
  - [Ejercicio 2 · Mapeo de fases de ataque y clasificación de vulnerabilidades](../../ejercicios/ud01.md#ej2-fases-vulnerabilidades-ataques) (`CE1e`, `CE1f`, `CE1g`, `CE1h`)
  - [Ejercicio 3 · Selección de herramientas de monitorización por tipo de organización](../../ejercicios/ud01.md#ej3-seleccion-monitorizacion) (`CE1i`)
- **Manual complementario:** [Entorno de laboratorio aislado para Hacking Ético](../../recursos/manuales/lab-aislado-pentesting.md)
- **Vídeo recomendado:** [UD1 · Fundamentos del hacking ético, marco legal y vulnerabilidades](../../recursos/videos.md#ud01-video)
