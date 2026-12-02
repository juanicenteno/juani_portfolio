---
title: "Punta Norte | Web + CRM de reservas"
summary: "Web y sistema de reservas propio para 22 departamentos en Playas Doradas: el CRM es la fuente de verdad de la ocupación, impide reservas superpuestas, registra señas y pagos, genera vouchers y sincroniza todo con Google Sheets."
category: client
order: 1
featured: true
image: ../../../assets/projects/gallery/pn_plano.png
galleryNote: "Las capturas del CRM usan datos de ejemplo."
gallery:
  - src: ../../../assets/projects/gallery/pn_hoy.png
    caption: "Hoy: ocupación por complejo, quién llega, quién sale y cuánto debe cada reserva."
  - src: ../../../assets/projects/gallery/pn_reservas.png
    caption: "Reservas: filtros por complejo, estado y fechas, con total, saldo y exportación a Excel o PDF."
  - src: ../../../assets/projects/gallery/pn_modal.png
    caption: "Ficha de una reserva grupal: el sistema muestra cuántas unidades quedan libres en esas fechas antes de guardar."
  - src: ../../../assets/projects/punta_norte.png
    caption: "La web pública, con los complejos, tarifas y la sección para empresas."
highlight: "CRM de reservas propio"
role: "Diseño y desarrollo completo: web, CRM, API y servidor"
technologies: ["Astro", "React 19", "Python", "FastAPI", "SQLite", "Google Sheets API", "openpyxl", "Nginx", "systemd"]
website: "https://puntanortedeptos.com/"
---

## El desafío

Punta Norte administra 22 departamentos repartidos en varios complejos de Playas Doradas, Sierra Grande, para turismo, familias y estadías corporativas. Las reservas llegaban por WhatsApp, teléfono y empresas con convenio, y se anotaban en planillas. No había una forma confiable de saber qué estaba libre, cuánto faltaba cobrar ni qué empresa debía qué.

Necesitaban dos cosas: una web propia para salir a vender, y un sistema de reservas que fuera la única fuente de verdad.

## Qué hice

### La web pública

- Sitio en **Astro** con los complejos, sus unidades, camas, capacidad y tarifas, una sección para **empresas**, destino y preguntas frecuentes.
- **Tarifas en un solo archivo**: se cargan en neto y el precio final con IVA se calcula solo, así actualizar precios no implica tocar componentes.
- Cada consulta sale por WhatsApp con un mensaje ya armado.

### El CRM de reservas (`/admin`)

- **Plano de ocupación**: grilla de departamentos por día, pintada por estado (reserva sin seña, con seña, bloqueo, uso interno, mantenimiento).
- **Reservas sin superposición**: el backend valida fechas y capacidad, y no deja cargar dos reservas en el mismo departamento para las mismas noches. Busca disponibilidad por cantidad de huéspedes.
- **Reservas grupales**: un grupo puede ocupar varios departamentos, con pagos y cancelaciones por grupo o por unidad.
- **Señas y pagos**: estado de la seña con fecha de vencimiento, pagos parciales y saldo calculado.
- **Empresas**: cuentas corporativas asociadas a cada reserva.
- **Vouchers** imprimibles y **adjuntos** por reserva (facturas en PDF o foto).
- **Exportaciones**: un Excel con resumen de ocupación y facturación, listado de reservas y el plano pintado, y un informe en PDF, todos con los filtros que estén aplicados.
- **Usuarios con roles** (administrador y operador) e **historial** de quién hizo cada cambio.
- **Pestaña Hoy**: quién llega, quién sale y qué hay que cobrar.

## Arquitectura

![Diagrama: el panel /admin pasa por Nginx hasta FastAPI, que valida y guarda en SQLite; FastAPI copia cada cambio a Google Sheets en segundo plano, genera Excel y PDF y guarda adjuntos en disco. Nginx también sirve la web pública estática, y un backup diario copia la base y los adjuntos.](../../../assets/projects/diagrams/crm-arquitectura-es.svg)

## Decisiones técnicas

- **El CRM es la fuente de verdad.** "Disponible" es la ausencia de una ocupación en la base: no hay disponibilidad que se pueda desincronizar.
- **Google Sheets en un solo sentido.** Cada alta, edición, cancelación o pago se copia a la planilla del cliente en segundo plano con una cuenta de servicio. Si Google falla, la reserva se guarda igual y queda un aviso en el log. La planilla nunca escribe en el CRM.
- **Backend mínimo.** FastAPI + SQLite, sin más infraestructura. Vouchers e informes se generan como HTML que el navegador imprime a PDF: cero dependencias extra en el servidor.
- **El panel es una isla de React** dentro del sitio en Astro: las páginas públicas no cargan nada del CRM.
- **Deploy en VPS** con systemd y Nginx, límite de subida ajustado para facturas escaneadas y un script de backup que incluye la base y los adjuntos.

## Resultado

La web está [online](https://puntanortedeptos.com/) y el equipo carga, cobra y controla todas las reservas desde un solo panel, con la planilla de siempre actualizada sola. Es el mismo enfoque que usé en el [bot y panel de Ayres Dorados](/projects/panel-reservas/), pero acá el sistema propio reemplaza a las planillas como fuente de verdad.
