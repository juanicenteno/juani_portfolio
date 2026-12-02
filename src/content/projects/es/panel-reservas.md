---
title: "Bot y panel de reservas | Ayres Dorados"
summary: "Bot en Python que cada hora compara las reservas de Todo Alojamiento con la grilla del hotel en Google Sheets, carga lo que falta y avisa sobreventas, más un panel /admin en tiempo real para la recepción."
category: client
order: 2
image: ../../../assets/projects/panel_reservas.png
galleryNote: "Capturas con datos de ejemplo."
gallery:
  - src: ../../../assets/projects/gallery/ad_alertas.png
    caption: "Alertas del bot por nivel, con qué hacer en cada caso y registro de quién la vio y quién la resolvió."
  - src: ../../../assets/projects/gallery/ad_noche.png
    caption: "Detalle de una noche con sobreventa: quién está en cada habitación, quién no tiene habitación asignada y qué va a departamento."
  - src: ../../../assets/projects/gallery/ad_ingresos.png
    caption: "Ingresos del día: cuánto cobrarle a cada huésped al llegar, con estado de pago y ficha en PDF."
  - src: ../../../assets/projects/gallery/ad_hoy.png
    caption: "Hoy: ocupación de la noche, llegadas, salidas y estado del bot."
  - src: ../../../assets/projects/gallery/ad_reportes.png
    caption: "Reportes: ocupación, facturación estimada, tarifa promedio y origen de las reservas."
highlight: "Detecta sobreventas cada hora"
role: "Diseño y desarrollo completo: bot, API, panel y servidor"
technologies: ["Python", "FastAPI", "SQLite", "React", "Astro", "Google Sheets API", "Playwright", "Node.js", "Nginx", "systemd"]
website: "https://www.ayresdorados.com/"
---

## El desafío

Ayres Dorados vende sus 20 habitaciones por Todo Alojamiento (el motor de reservas que reparte la disponibilidad a las distintas plataformas), pero la recepción organiza el hotel en una grilla de Google Sheets cargada a mano. Cuando las dos no coincidían aparecían reservas sin habitación, cargas duplicadas o, en el peor caso, más huéspedes que lugares. Controlarlo era revisar planillas una por una.

## Qué hice

Un sistema que hace ese control solo y lo muestra en un panel dentro del sitio del hotel.

- **Bot que corre cada hora**, de 7 a 23: trae las reservas por la API oficial de Todo Alojamiento, baja la grilla del Drive y las compara día por día, contando los dos departamentos que el hotel usa como capacidad extra.
- **Carga automática en la grilla**: lo que está vendido y falta en el Drive se escribe solo en casillas libres, marcado en verde. Nunca borra ni pisa nada.
- **Alertas por nivel**: sobreventas, reservas sin lugar, cancelaciones que siguen cargadas y diferencias de nombres o fechas, con un resumen diario por mail y en la propia planilla.
- **Panel /admin** en [ayresdorados.com](https://www.ayresdorados.com/), con login y dos roles (recepción y administrador):
  - **Hoy**: ocupación de la noche, quién llega, quién sale y el estado del bot.
  - **Alertas**: cada una se marca como revisada o resuelta, y queda registrado quién lo hizo.
  - **Calendario mensual** con colores según ocupación (normal, usa departamentos, sobreventa); al tocar un día se ve quién está en cada habitación y en cada departamento.
  - **Ingresos**: quién llega cada día y cuánto hay que cobrarle, con total, pagos registrados, saldo y estado de pago (debe todo, señado, pagado), más una ficha imprimible por reserva para la recepción.
  - **Reservas** con buscador, **reportes** de ingresos, tarifa promedio y origen de las reservas, e **historial** completo para el administrador.
  - **Avisos en vivo**: el panel consulta cada minuto y, si el bot encontró algo nuevo, suena y muestra una notificación del navegador.

## Arquitectura

![Diagrama: Todo Alojamiento y su extranet alimentan al bot en Python, que lee y escribe la grilla de Google Sheets, manda un resumen diario y guarda cada corrida en SQLite; el panel /admin consulta esos datos a través de Nginx y FastAPI.](../../../assets/projects/diagrams/bot-arquitectura-es.svg)

El bot y el panel están desacoplados: el bot escribe en SQLite lo que encontró en cada corrida, y la API solo lee y registra lo que hace la recepción. Si el panel se cae, el control sigue corriendo; si el bot falla, el panel lo muestra en rojo.

## Decisiones técnicas

- **Solo lectura sobre Todo Alojamiento.** El bot usa la API para PMS (OTA XML) con consultas que no dejan marcas en el sistema. Si la API falla, un robot con Playwright descarga el listado desde la extranet, con pausas de persona y reutilizando la sesión.
- **Google Sheets sigue siendo la herramienta de la recepción.** El bot escribe con la API oficial y una cuenta de servicio, celda por celda, sin cambiar la forma de trabajar del hotel.
- **Modo simulación.** Antes de escribir en la planilla real, el bot corrió avisando qué cargaría, para validar las reglas con datos reales sin riesgo.
- **Backend chico y autocontenido.** FastAPI con SQLite, escuchando solo en `127.0.0.1` detrás de Nginx. Sesiones con cookie firmada (HMAC), bloqueo de 10 minutos tras 5 intentos fallidos y sin documentación pública de la API.
- **El panel es una isla de React** dentro del sitio en Astro que ya había hecho para el hotel: no suma peso a las páginas públicas y no está indexado.
- **Todo en el VPS con systemd**: un timer para el bot (con una demora al azar para no consultar siempre en el mismo segundo), un servicio para la API y otro opcional para avisos por WhatsApp con Node.js.

## Resultado

La recepción ve en una sola pantalla lo que antes había que cruzar entre dos sistemas, sabe qué cobrarle a cada huésped al llegar, y las sobreventas se detectan dentro de la hora en la que aparecen, no el día que llega el huésped.
