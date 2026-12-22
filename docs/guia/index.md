---
hide:
  - navigation
---

# Guía didáctica

## Presentación

El módulo **Hacking ético (`5025`)** capacita al alumnado del Curso de Especialización en Ciberseguridad TI para planificar y ejecutar pruebas de intrusión autorizadas (*pentesting*) en entornos de laboratorio aislados, evaluando redes inalámbricas, sistemas y redes internas, post-explotación controlada y seguridad de aplicaciones web (OWASP Top 10) con enfoque **Red Team / Blue Team**.

## Características del módulo profesional

| Característica | Detalle |
| :--- | :--- |
| **Código oficial** | `5025` — Hacking ético |
| **Curso de especialización** | CE Ciberseguridad en Entornos de las TI (Grado Superior · Nivel Máster de FP) |
| **Normativa de referencia** | RD 479/2020 (`BOE-A-2020-4963`) |
| **Duración básica estatal** | 65 horas (7 créditos ECTS) |
| **Atribución docente** | Cuerpo de Profesores de Enseñanza Secundaria · Especialidad Informática |

## Metodología y entregas

Todas las prácticas se realizan estrictamente en **laboratorios virtuales aislados** (máquinas vulnerables locales, contenedores OWASP Juice Shop / DVWA y redes internas sin salida a terceros) bajo reglas de alcance, legalidad y documentación profesional.

!!! info "Gestión de entregas, plazos y avisos de grupo"
    Las entregas evaluables, plazos concretos, pruebas y avisos específicos de cada grupo se gestionan a través de **Aules**.

## Contenidos del módulo profesional

| Unidad | Título | RA asociado | Peso del RA | Boletín |
| :---: | :--- | :---: | :---: | :---: |
| **UD1** | [Fundamentos del hacking ético, marco legal y vulnerabilidades](../temario/ud01/index.md) | [RA1](resultados-aprendizaje/ra1.md) | 20 % | [Boletín UD1](../ejercicios/ud01.md) |
| **UD2** | [Auditoría y defensa de comunicaciones inalámbricas](../temario/ud02/index.md) | [RA2](resultados-aprendizaje/ra2.md) | 20 % | [Boletín UD2](../ejercicios/ud02.md) |
| **UD3** | [Reconocimiento, ataques de red y explotación controlada](../temario/ud03/index.md) | [RA3](resultados-aprendizaje/ra3.md) | 20 % | [Boletín UD3](../ejercicios/ud03.md) |
| **UD4** | [Post-explotación, auditoría de contraseñas y pivoting](../temario/ud04/index.md) | [RA4](resultados-aprendizaje/ra4.md) | 20 % | [Boletín UD4](../ejercicios/ud04.md) |
| **UD5** | [Auditoría y defensa de aplicaciones web (OWASP Top 10)](../temario/ud05/index.md) | [RA5](resultados-aprendizaje/ra5.md) | 20 % | [Boletín UD5](../ejercicios/ud05.md) |

## Contenidos mínimos

| Unidad / RA | Contenidos mínimos exigibles |
| :---: | :--- |
| **UD1 · [RA1](resultados-aprendizaje/ra1.md)** *(20 %)* | Definir terminología, marco ético-legal, alcance (RoE), triada CIA+A, fases PTES, tipología de vulnerabilidades y selección de herramientas. |
| **UD2 · [RA2](resultados-aprendizaje/ra2.md)** *(20 %)* | Configurar modos de interfaz Wi-Fi, analizar cifrados (WEP/WPA2/WPA3), capturar tráfico en laboratorio, evaluar BLE/RFID/NFC y ejecutar ejercicios Red/Blue Team con informe. |
| **UD3 · [RA3](resultados-aprendizaje/ra3.md)** *(20 %)* | Ejecutar reconocimiento pasivo y activo (Nmap), interceptación controlada y análisis MITM en laboratorio, validación de exploits y defensas de red. |
| **UD4 · [RA4](resultados-aprendizaje/ra4.md)** *(20 %)* | Administrar sistemas remotos por CLI, auditar robustez de contraseñas (Hashcat/John), comprender pivoting/movimiento lateral y detectar mecanismos de persistencia. |
| **UD5 · [RA5](resultados-aprendizaje/ra5.md)** *(20 %)* | Evaluar autenticación web, inventariar stack web, interceptar flujo HTTP con proxy, detectar vulnerabilidades manuales y automatizadas (ZAP/Burp) y mitigarlas. |

## Bibliografía recomendada

| Portada | Título | Autor/es | Editorial | Año | ISBN |
| :---: | :--- | :--- | :--- | :---: | :--- |
| [![Portada Hacking ético](../assets/bibliografia/berenguel-2024.svg){ .book-cover-thumb }](../recursos/bibliografia/berenguel-2024.md) | [**Hacking ético**](../recursos/bibliografia/berenguel-2024.md) | José Luis Berenguel Gómez · Pablo Esteban Sánchez | Ediciones Paraninfo | 2024 | `978-84-283-6267-2` |
| [![Portada Hacking Ético (3.ª ed.)](../assets/bibliografia/herrero-2022.svg){ .book-cover-thumb }](../recursos/bibliografia/herrero-2022.md) | [**Hacking Ético (3.ª ed.)**](../recursos/bibliografia/herrero-2022.md) | Luis Herrero Pérez | RA-MA Editorial | 2022 | `978-84-18971-79-2` |
| [![Portada Penetration Testing: A Hands-On Introduction to Hacking](../assets/bibliografia/weidman-2014.svg){ .book-cover-thumb }](../recursos/bibliografia/weidman-2014.md) | [**Penetration Testing: A Hands-On Introduction to Hacking**](../recursos/bibliografia/weidman-2014.md) | Georgia Weidman | No Starch Press | 2014 | `978-1-59327-564-8` |

## Evaluación

### Resultados de aprendizaje

| RA | Resultado de aprendizaje | Unidad | Peso en el módulo |
| :---: | :--- | :---: | :---: |
| [**RA1**](resultados-aprendizaje/ra1.md) | [Determina herramientas de monitorización para detectar vulnerabilidades aplicando técnicas de hacking ético.](resultados-aprendizaje/ra1.md) | [UD1](../temario/ud01/index.md) | **20 %** |
| [**RA2**](resultados-aprendizaje/ra2.md) | [Ataca y defiende en entornos de prueba, comunicaciones inalámbricas consiguiendo acceso a redes para demostrar sus vulnerabilidades.](resultados-aprendizaje/ra2.md) | [UD2](../temario/ud02/index.md) | **20 %** |
| [**RA3**](resultados-aprendizaje/ra3.md) | [Ataca y defiende en entornos de prueba, redes y sistemas consiguiendo acceso a información y sistemas de terceros.](resultados-aprendizaje/ra3.md) | [UD3](../temario/ud03/index.md) | **20 %** |
| [**RA4**](resultados-aprendizaje/ra4.md) | [Consolida y utiliza sistemas comprometidos garantizando accesos futuros.](resultados-aprendizaje/ra4.md) | [UD4](../temario/ud04/index.md) | **20 %** |
| [**RA5**](resultados-aprendizaje/ra5.md) | [Ataca y defiende en entornos de prueba, aplicaciones web consiguiendo acceso a datos o funcionalidades no autorizadas.](resultados-aprendizaje/ra5.md) | [UD5](../temario/ud05/index.md) | **20 %** |
| **Total** | **5 resultados de aprendizaje** | **5 UDs** | **100 %** |

### Criterios de evaluación

Utiliza el filtro por **RA** o el buscador para consultar los **31 criterios de evaluación** oficiales (`RD 479/2020`).

<div class="ce-filter-widget" data-ce-filter-widget>
  <div class="ce-filter-controls">
    <div class="ce-filter-pills" role="group" aria-label="Filtrar criterios por Resultado de Aprendizaje">
      <button type="button" class="ce-pill is-active" data-ra="ALL" aria-pressed="true">Todos (31)</button>
      <button type="button" class="ce-pill" data-ra="RA1" aria-pressed="false">RA1 (20 %)</button>
      <button type="button" class="ce-pill" data-ra="RA2" aria-pressed="false">RA2 (20 %)</button>
      <button type="button" class="ce-pill" data-ra="RA3" aria-pressed="false">RA3 (20 %)</button>
      <button type="button" class="ce-pill" data-ra="RA4" aria-pressed="false">RA4 (20 %)</button>
      <button type="button" class="ce-pill" data-ra="RA5" aria-pressed="false">RA5 (20 %)</button>
    </div>
    <div class="ce-filter-row">
      <input type="search" class="ce-search-input" placeholder="Buscar por código (ej. CE1a) o palabra clave..." aria-label="Buscar criterio de evaluación" />
      <div class="ce-summary" aria-live="polite">
        <span class="ce-badge">Criterios: <strong data-ce-count>31</strong></span>
        <span class="ce-badge">Peso en RA: <strong data-ce-ra-sum>—</strong></span>
        <span class="ce-badge">Peso global: <strong data-ce-global-sum>100,00 %</strong></span>
      </div>
    </div>
  </div>
  <div class="ce-ra-banner" hidden></div>
  <div class="ce-table-wrap">
    <table class="ce-table">
      <thead>
        <tr>
          <th>RA</th>
          <th>Código</th>
          <th>Criterio de evaluación</th>
          <th class="num">Peso en RA</th>
          <th class="num">Peso global</th>
        </tr>
      </thead>
      <tbody>
        <tr data-ra="RA1" data-peso-ra="12.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1a</td><td>Se ha definido la terminología esencial del hacking ético.</td><td class="num">12 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="11.00" data-peso-global="2.20"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1b</td><td>Se han identificado los conceptos éticos y legales frente al ciberdelito.</td><td class="num">11 %</td><td class="num">2,20 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="11.00" data-peso-global="2.20"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1c</td><td>Se ha definido el alcance y condiciones de un test de intrusión.</td><td class="num">11 %</td><td class="num">2,20 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="11.00" data-peso-global="2.20"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1d</td><td>Se han identificado los elementos esenciales de seguridad: confidencialidad, autenticidad, integridad y disponibilidad.</td><td class="num">11 %</td><td class="num">2,20 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="11.00" data-peso-global="2.20"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1e</td><td>Se han identificado las fases de un ataque seguidas por un atacante.</td><td class="num">11 %</td><td class="num">2,20 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="11.00" data-peso-global="2.20"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1f</td><td>Se han analizado y definido los tipos vulnerabilidades.</td><td class="num">11 %</td><td class="num">2,20 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="11.00" data-peso-global="2.20"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1g</td><td>Se han analizado y definido los tipos de ataque.</td><td class="num">11 %</td><td class="num">2,20 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="11.00" data-peso-global="2.20"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1h</td><td>Se han determinado y caracterizado las diferentes vulnerabilidades existentes.</td><td class="num">11 %</td><td class="num">2,20 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="11.00" data-peso-global="2.20"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1i</td><td>Se han determinado las herramientas de monitorización disponibles en el mercado adecuadas en función del tipo de organización.</td><td class="num">11 %</td><td class="num">2,20 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="15.00" data-peso-global="3.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2a</td><td>Se han configurado los distintos modos de funcionamiento de las tarjetas de red inalámbricas.</td><td class="num">15 %</td><td class="num">3,00 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="15.00" data-peso-global="3.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2b</td><td>Se han descrito las técnicas de encriptación de las redes inalámbricas y sus puntos vulnerables.</td><td class="num">15 %</td><td class="num">3,00 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="14.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2c</td><td>Se han detectado redes inalámbricas y se ha capturado tráfico de red como paso previo a su ataque.</td><td class="num">14 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="14.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2d</td><td>Se ha accedido a redes inalámbricas vulnerables.</td><td class="num">14 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="14.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2e</td><td>Se han caracterizado otros sistemas de comunicación inalámbricos y sus vulnerabilidades.</td><td class="num">14 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="14.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2f</td><td>Se han utilizado técnicas de “Equipo Rojo y Azul”.</td><td class="num">14 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="14.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2g</td><td>Se han realizado informes sobre las vulnerabilidades detectadas.</td><td class="num">14 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="20.00" data-peso-global="4.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3a</td><td>Se ha recopilado información sobre la red y sistemas objetivo mediante técnicas pasivas.</td><td class="num">20 %</td><td class="num">4,00 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="20.00" data-peso-global="4.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3b</td><td>Se ha creado un inventario de equipos, cuentas de usuario y potenciales vulnerabilidades de la red y sistemas objetivo mediante técnicas activas.</td><td class="num">20 %</td><td class="num">4,00 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="20.00" data-peso-global="4.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3c</td><td>Se ha interceptado tráfico de red de terceros para buscar información sensible.</td><td class="num">20 %</td><td class="num">4,00 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="20.00" data-peso-global="4.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3d</td><td>Se ha realizado un ataque de intermediario, leyendo, insertando y modificando, a voluntad, el tráfico intercambiado por dos extremos remotos.</td><td class="num">20 %</td><td class="num">4,00 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="20.00" data-peso-global="4.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3e</td><td>Se han comprometido sistemas remotos explotando sus vulnerabilidades.</td><td class="num">20 %</td><td class="num">4,00 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="25.00" data-peso-global="5.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4a</td><td>Se han administrado sistemas remotos a través de herramientas de línea de comandos.</td><td class="num">25 %</td><td class="num">5,00 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="25.00" data-peso-global="5.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4b</td><td>Se han comprometido contraseñas a través de ataques de diccionario, tablas rainbow y fuerza bruta contra sus versiones encriptadas.</td><td class="num">25 %</td><td class="num">5,00 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="25.00" data-peso-global="5.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4c</td><td>Se ha accedido a sistemas adicionales a través de sistemas comprometidos.</td><td class="num">25 %</td><td class="num">5,00 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="25.00" data-peso-global="5.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4d</td><td>Se han instalado puertas traseras para garantizar accesos futuros a los sistemas comprometidos.</td><td class="num">25 %</td><td class="num">5,00 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="17.00" data-peso-global="3.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5a</td><td>Se han identificado los distintos sistemas de autenticación web, destacando sus debilidades y fortalezas.</td><td class="num">17 %</td><td class="num">3,40 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="17.00" data-peso-global="3.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5b</td><td>Se ha realizado un inventario de equipos, protocolos, servicios y sistemas operativos que proporcionan el servicio de una aplicación web.</td><td class="num">17 %</td><td class="num">3,40 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="17.00" data-peso-global="3.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5c</td><td>Se ha analizado el flujo de las interacciones realizadas entre el navegador y la aplicación web durante su uso normal.</td><td class="num">17 %</td><td class="num">3,40 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="17.00" data-peso-global="3.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5d</td><td>Se han examinado manualmente aplicaciones web en busca de las vulnerabilidades más habituales.</td><td class="num">17 %</td><td class="num">3,40 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="16.00" data-peso-global="3.20"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5e</td><td>Se han usado herramientas de búsquedas y explotación de vulnerabilidades web.</td><td class="num">16 %</td><td class="num">3,20 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="16.00" data-peso-global="3.20"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5f</td><td>Se ha realizado la búsqueda y explotación de vulnerabilidades web mediante herramientas software.</td><td class="num">16 %</td><td class="num">3,20 %</td></tr>
        <tr class="ce-empty-row" hidden>
          <td colspan="5">No hay criterios de evaluación que coincidan con el filtro seleccionado.</td>
        </tr>
      </tbody>
      <tfoot>
        <tr>
          <td colspan="3">Total visible</td>
          <td class="num" data-ce-foot-ra>—</td>
          <td class="num" data-ce-foot-global>100,00 %</td>
        </tr>
      </tfoot>
    </table>
  </div>
</div>

### Instrumentos de evaluación

| Instrumento | Descripción | Ficha |
| :--- | :--- | :---: |
| [**Pruebas objetivas**](instrumentos/pruebas-objetivas.md) | Pruebas prácticas individuales y supuestos técnicos evaluando los criterios oficiales del módulo | [Ver detalle](instrumentos/pruebas-objetivas.md) |
| [**Actividades entregables**](instrumentos/actividades-entregables.md) | Boletines prácticos, laboratorios reproducibles, informes técnicos y repositorios entregados en Aules/GitHub | [Ver detalle](instrumentos/actividades-entregables.md) |
| [**Observación directa**](instrumentos/observacion-directa.md) | Seguimiento continuo en el aula de la metodología de trabajo, seguridad, depuración y rigor técnico | [Ver detalle](instrumentos/observacion-directa.md) |
| [**Exposiciones y defensa**](instrumentos/exposiciones.md) | Defensa técnica oral y demostración en vivo de los resultados, arquitecturas y evidencias generadas | [Ver detalle](instrumentos/exposiciones.md) |

## Contacto del profesor

| Campo | Información |
| :--- | :--- |
| **Docente** | Miguel Ángel Tomás Amat |
| **Centro** | IES Poeta Paco Mollà (Petrer) |
| **Correo electrónico** | `migueltomas.informatica@iespacomolla.es` |
| **GitHub** | [github.com/migueltomasamat](https://github.com/migueltomasamat) |
| **Tutorías y avisos de grupo** | Consultar horarios y convocatorias actualizadas en **Aules** |
