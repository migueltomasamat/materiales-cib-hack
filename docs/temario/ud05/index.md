---
hide:
  - navigation
---

# UD5 · Auditoría y defensa de aplicaciones web (OWASP Top 10)

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA5](../../guia/resultados-aprendizaje/ra5.md)** (*Ataca y defiende en entornos de prueba, aplicaciones web consiguiendo acceso a datos o funcionalidades no autorizadas.*, **20 %** del módulo) cubriendo `CE5a`–`CE5f`.

---

## 1. Autenticación web, inventario y análisis del flujo HTTP (`CE5a`, `CE5b`, `CE5c`)

La auditoría de aplicaciones web parte de evaluar los mecanismos de **autenticación y gestión de sesiones** (cookies `HttpOnly`/`Secure`/`SameSite`, tokens JWT, OAuth2/OIDC y protección frente a fuerza bruta), inventariar el *stack* completo (proxy, servidor web, framework, APIs y cabeceras) e interceptar con **OWASP ZAP** o **Burp Suite** el flujo normal navegador↔servidor para mapear todos los puntos de entrada.

<iframe class="anatomy-embed" src="../../assets/ud05/auditoria-web-owasp.html" loading="lazy"></iframe>

## 2. Examen manual, herramientas de auditoría web y remediación (`CE5d`, `CE5e`, `CE5f`)

Sobre entornos vulnerables locales autorizados (**OWASP Juice Shop**) combinamos el **examen manual** (control de acceso roto/IDOR, inyección SQL, XSS, CSRF, SSRF y fallos de lógica) con **herramientas automatizadas** (`OWASP ZAP`, `Nikto`, `Nuclei`), documentando cada hallazgo con evidencia reproducible y corrección en código.

<iframe class="anatomy-embed" src="../../assets/ud05/mitigacion-owasp-top10.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD5](../../ejercicios/ud05.md)
  - [Ejercicio 1 · Evaluación de autenticación, inventario web y proxy HTTP](../../ejercicios/ud05.md#ej1-autenticacion-inventario-proxy) (`CE5a`, `CE5b`, `CE5c`)
  - [Ejercicio 2 · Examen manual de vulnerabilidades OWASP Top 10](../../ejercicios/ud05.md#ej2-auditoria-manual-web) (`CE5d`)
  - [Ejercicio 3 · Escaneo automatizado con OWASP ZAP e informe consolidado](../../ejercicios/ud05.md#ej3-herramientas-automatizadas-web) (`CE5e`, `CE5f`)
- **Manual complementario:** [Entorno de laboratorio aislado para Hacking Ético](../../recursos/manuales/lab-aislado-pentesting.md)
- **Vídeo recomendado:** [UD5 · Auditoría y defensa de aplicaciones web (OWASP Top 10)](../../recursos/videos.md#ud05-video)
