---
title: "Yvy Travel | Agencia de viajes"
summary: "Sitio para una agencia de viajes de Buenos Aires y Misiones, hecho con Next.js 16: identidad visual propia y un armador de viajes que convierte cada consulta en un mensaje de WhatsApp listo para responder."
category: client
order: 3
image: ../../../assets/projects/yvy_travel.png
highlight: "Armador de viajes → WhatsApp"
role: "Diseño, desarrollo y despliegue en VPS"
technologies: ["Next.js 16", "React 19", "TypeScript", "Tailwind CSS 4", "PM2", "Nginx"]
website: "https://yvytravel.com/"
---

## El desafío

Yvy Travel es una agencia de viajes con raíces misioneras, con oficinas en Buenos Aires y Misiones. Vende paquetes armados y viajes a medida, y casi todas sus ventas se cierran por WhatsApp. Necesitaba un sitio que transmitiera la marca y que trajera consultas con la información completa, no un "hola, ¿precio?".

## Qué hice

Diseñé y desarrollé el sitio a partir del manual de marca de la agencia.

- **Identidad visual trasladada a la web**: paleta verde y arena, tipografía serif, un sello de pasaporte animado y un mapa antiguo de la región guaraní como textura.
- **Hero con fotos de destinos** que rotan con efecto Ken Burns, y una línea que recorre la pantalla como una ruta de viaje.
- **Armador de viajes en 4 pasos**: destino, fechas y pasajeros, transporte y servicios, y estilo de viaje. Al final arma un mensaje de WhatsApp con todo el pedido, así la agencia puede cotizar sin repreguntar.
- **Salidas y destinos destacados**: cada tarjeta de destino abre el armador con ese destino ya elegido.
- **SEO local**: metadatos, Open Graph, sitemap y robots generados por Next.js.

## Decisiones técnicas

- **Next.js 16 con App Router.** Casi todo se renderiza en el servidor; solo el hero, el header y el armador son componentes de cliente.
- **Imágenes optimizadas por Next.** Las fotos se importan de forma estática y se sirven en AVIF o WebP, con caché larga porque su URL cambia si cambia el archivo.
- **Contenido en archivos de datos.** Destinos, salidas y datos de contacto viven en `lib/`, así actualizar el sitio no implica tocar componentes.
- **Desplegado en un VPS propio** con PM2 y Nginx como proxy, HTTPS con Certbot y headers de seguridad configurados en Next.

## Resultado

Un sitio con identidad propia, rápido en celular, donde cada consulta llega por WhatsApp con destino, fechas, cantidad de pasajeros y servicios ya definidos. Está [online](https://yvytravel.com/).
