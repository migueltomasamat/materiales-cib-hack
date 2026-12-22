---
hide:
  - navigation
---

# UD4 · Post-explotación, auditoría de contraseñas y pivoting

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA4](../../guia/resultados-aprendizaje/ra4.md)** (*Consolida y utiliza sistemas comprometidos garantizando accesos futuros.*, **20 %** del módulo) cubriendo `CE4a`–`CE4d`.

---

## 1. Administración remota CLI y auditoría de contraseñas (`CE4a`, `CE4b`)

Tras obtener acceso controlado en un entorno de pruebas, la fase de post-explotación evalúa el alcance real del riesgo: administración remota por línea de comandos, detección de permisos mal configurados y **auditoría de robustez de contraseñas** (ataques de diccionario con reglas, fuerza bruta y análisis del porqué las **tablas rainbow** fracasan frente a hashes modernos con *salt* aleatorio como **Argon2id / bcrypt / PBKDF2**).

<iframe class="anatomy-embed" src="../../assets/ud04/post-explotacion-contrasenas.html" loading="lazy"></iframe>

## 2. Pivoting, persistencia controlada y detección defensiva (`CE4c`, `CE4d`)

El análisis de **pivoting** (túneles SSH/SOCKS hacia redes internas secundarias) y de mecanismos de **persistencia / puertas traseras** (tareas `cron`, servicios `systemd`, claves `authorized_keys`) se estudia desde una doble perspectiva: demostrar el riesgo de una mala segmentación en laboratorio y configurar controles defensivos (**auditd**, **FIM**, filtrado de salida y limpieza certificada de artefactos de prueba).

<iframe class="anatomy-embed" src="../../assets/ud04/defensa-movimiento-lateral.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD4](../../ejercicios/ud04.md)
  - [Ejercicio 1 · Administración remota CLI y auditoría de contraseñas](../../ejercicios/ud04.md#ej1-cli-auditoria-contrasenas) (`CE4a`, `CE4b`)
  - [Ejercicio 2 · Demostración de pivoting en laboratorio y defensa Zero Trust](../../ejercicios/ud04.md#ej2-pivoting-segmentacion) (`CE4c`)
  - [Ejercicio 3 · Análisis de persistencia, reglas auditd y acta de limpieza](../../ejercicios/ud04.md#ej3-persistencia-deteccion-limpieza) (`CE4d`)
- **Manual complementario:** [Estructura profesional de un informe de pentesting (CVSS v4)](../../recursos/manuales/informe-pentesting.md)
- **Vídeo recomendado:** [UD4 · Post-explotación, auditoría de contraseñas y pivoting](../../recursos/videos.md#ud04-video)
