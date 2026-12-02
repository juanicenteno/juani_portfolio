---
title: "Altos del Iguazú | Hotel (in progress)"
summary: "A Next.js 15 redesign for a hotel in Puerto Iguazú: three languages with translated routes, full technical SEO and a date search wired to the hotel's PxSol booking engine."
category: client
order: 4
image: ../../../assets/projects/altos_iguazu.png
highlight: "In progress"
role: "Audit, design, development and booking engine integration"
technologies: ["Next.js 15", "React 19", "TypeScript", "next-intl", "PxSol", "yet-another-react-lightbox"]
---

## The challenge

Altos del Iguazú is a 3-star hotel 20 minutes from the Iguazú Falls. It had two websites: a generic template from its hotel software provider (PxSol), with the booking engine but no identity, and its own React + Vite version with a better design but no SSR, no per-page SEO, a translation widget and "bookings" that ended up in WhatsApp.

The goal is to keep the best of each: the identity and real photos of its own version, and the direct booking and SEO of the PxSol one.

## What I'm doing

- **An audit of both sites** before writing any code: performance, SEO, languages, bookings and content inconsistencies (phone numbers, room types, expired promos).
- **A new design**, different from the other hotels: a full-screen photo, large and simple copy that any guest can follow, young or old, and a sticky "Book" bar on mobile.
- **A date, guests and promo code search** wired to the hotel's PxSol booking engine: the search is registered in the engine and the user lands on real availability with everything pre-filled. If the engine doesn't respond, it offers to continue on WhatsApp.
- **Spanish, English and Portuguese with translated routes** (`/en/rooms`, `/pt/quartos`), replacing the translation widget that search engines couldn't index.
- **A filterable gallery with a lightbox**, reused on each room's page.

## Technical decisions

- **Next.js 15 with the App Router**, server components by default and client components only for the search, the menu and the gallery.
- **The integration is isolated in one module.** All communication with PxSol lives in `lib/pxsol.ts`, so it can move to their official API (real availability and prices on the site) without touching the components.
- **Full technical SEO**: metadata, canonical and hreflang per page, a sitemap with per-language alternates, and non-text data kept apart from translations.
- **Migrating without breaking bookings.** The engine currently lives on the existing domain; the plan includes agreeing with PxSol where it will live and 301 redirects from the old URLs before switching the domain.

## Status

The redesign and the search integration are done and approved. Still to come: the contact form, reviews, a map, a review of the translations and the domain switch.
