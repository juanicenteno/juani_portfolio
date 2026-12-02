---
title: "Altos del Iguazú | Hotel (en desarrollo)"
summary: "Rediseño del sitio de un hotel en Puerto Iguazú en Next.js 15: tres idiomas con rutas traducidas, SEO técnico completo y un buscador de fechas conectado al motor de reservas PxSol del hotel."
category: client
order: 4
image: ../../../assets/projects/altos_iguazu.png
highlight: "En desarrollo"
role: "Diagnóstico, diseño, desarrollo e integración del motor de reservas"
technologies: ["Next.js 15", "React 19", "TypeScript", "next-intl", "PxSol", "yet-another-react-lightbox"]
---

## El desafío

Altos del Iguazú es un hotel 3 estrellas a 20 minutos de las Cataratas. Tenía dos webs: una plantilla genérica del proveedor de software hotelero (PxSol), con el motor de reservas pero sin identidad, y una versión propia en React + Vite con mejor diseño pero sin SSR, sin SEO por página, con traducción por widget y "reservas" que terminaban en WhatsApp.

La idea es quedarse con lo mejor de cada una: la identidad y las fotos reales de la versión propia, y la reserva directa y el SEO de la de PxSol.

## Qué estoy haciendo

- **Diagnóstico de las dos webs** antes de escribir código: performance, SEO, idiomas, reservas e inconsistencias de contenido (teléfonos, tipos de habitación, promos vencidas).
- **Diseño nuevo**, distinto al de los otros hoteles: foto a pantalla completa, textos grandes y simples pensados para que lo entienda cualquier huésped, de un joven a un adulto mayor, y una barra fija de "Reservar" en celular.
- **Buscador de fechas, huéspedes y código promocional** conectado al motor de reservas PxSol del hotel: la búsqueda se registra en el motor y el usuario llega a la disponibilidad real con todo precargado. Si el motor no responde, ofrece seguir por WhatsApp.
- **Español, inglés y portugués con rutas traducidas** (`/en/rooms`, `/pt/quartos`), reemplazando el widget de traducción que no indexaba.
- **Galería con filtros y lightbox**, reutilizada en la ficha de cada habitación.

## Decisiones técnicas

- **Next.js 15 con App Router**, componentes de servidor por defecto y de cliente solo para el buscador, el menú y la galería.
- **Integración aislada en un módulo.** Toda la comunicación con PxSol vive en `lib/pxsol.ts`, para poder pasar a su API oficial (disponibilidad y precios reales en el sitio) sin tocar los componentes.
- **SEO técnico completo**: metadatos, canonical y hreflang por página, sitemap con alternates por idioma y datos sin texto separados de las traducciones.
- **Migración sin romper reservas.** El motor vive hoy en el dominio actual; el plan incluye acordar con PxSol dónde va a vivir y redirecciones 301 desde las URLs viejas antes de cambiar el dominio.

## Estado

El rediseño y la integración del buscador están hechos y aprobados. Falta el formulario de contacto, reseñas, mapa, la revisión de las traducciones y el cambio de dominio.
