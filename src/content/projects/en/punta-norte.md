---
title: "Punta Norte | Website + booking CRM"
summary: "Website and custom booking system for 22 apartments in Playas Doradas: the CRM is the source of truth for occupancy, blocks overlapping bookings, tracks deposits and payments, issues vouchers and syncs everything to Google Sheets."
category: client
order: 1
featured: true
image: ../../../assets/projects/gallery/pn_plano.png
galleryNote: "CRM screenshots use sample data."
gallery:
  - src: ../../../assets/projects/gallery/pn_hoy.png
    caption: "Today: occupancy per complex, who arrives, who leaves and how much each booking still owes."
  - src: ../../../assets/projects/gallery/pn_reservas.png
    caption: "Bookings: filters by complex, status and dates, with total, balance and Excel or PDF export."
  - src: ../../../assets/projects/gallery/pn_modal.png
    caption: "A group booking: the system shows how many units are still free for those dates before saving."
  - src: ../../../assets/projects/punta_norte.png
    caption: "The public website, with the complexes, rates and a section for companies."
highlight: "Custom booking CRM"
role: "Full design and development: website, CRM, API and server"
technologies: ["Astro", "React 19", "Python", "FastAPI", "SQLite", "Google Sheets API", "openpyxl", "Nginx", "systemd"]
website: "https://puntanortedeptos.com/"
---

## The challenge

Punta Norte manages 22 apartments across several complexes in Playas Doradas, Sierra Grande, for tourists, families and corporate stays. Bookings came in through WhatsApp, phone calls and partner companies, and were written down in spreadsheets. There was no reliable way to know what was free, how much was still owed, or which company owed what.

They needed two things: their own website to sell from, and a booking system that would be the single source of truth.

## What I did

### The public website

- An **Astro** site with the complexes, their units, beds, capacity and rates, a section for **companies**, the destination and an FAQ.
- **Rates in a single file**: they are entered net of tax and the final price with VAT is calculated automatically, so updating prices never means touching components.
- Every inquiry goes out through WhatsApp with a pre-filled message.

### The booking CRM (`/admin`)

- **Occupancy board**: a grid of apartments by day, colored by status (booking without deposit, with deposit, block, internal use, maintenance).
- **No overlapping bookings**: the backend validates dates and capacity and won't allow two bookings in the same apartment for the same nights. It searches availability by number of guests.
- **Group bookings**: a group can take several apartments, with payments and cancellations per group or per unit.
- **Deposits and payments**: deposit status with a due date, partial payments and a calculated balance.
- **Companies**: corporate accounts linked to each booking.
- Printable **vouchers** and **attachments** per booking (invoices as PDF or photo).
- **Exports**: an Excel workbook with an occupancy and revenue summary, the booking list and the colored board, plus a PDF report, all using whatever filters are applied.
- **Users with roles** (admin and operator) and a **history** of who changed what.
- **Today tab**: who arrives, who leaves and what needs to be collected.

## Architecture

![Diagram: the /admin dashboard goes through Nginx to FastAPI, which validates and stores data in SQLite; FastAPI copies every change to Google Sheets in the background, generates Excel and PDF files and stores attachments on disk. Nginx also serves the static public website, and a daily backup copies the database and attachments.](../../../assets/projects/diagrams/crm-arquitectura-en.svg)

## Technical decisions

- **The CRM is the source of truth.** "Available" means there is no occupancy row in the database: there is no availability that can drift out of sync.
- **One-way Google Sheets sync.** Every create, edit, cancellation or payment is copied to the client's spreadsheet in the background with a service account. If Google fails, the booking is still saved and a warning is logged. The spreadsheet never writes to the CRM.
- **A minimal backend.** FastAPI + SQLite, no extra infrastructure. Vouchers and reports are generated as HTML that the browser prints to PDF: zero extra dependencies on the server.
- **The dashboard is a React island** inside the Astro site: public pages load nothing from the CRM.
- **Deployed on a VPS** with systemd and Nginx, an upload limit tuned for scanned invoices, and a backup script that covers both the database and the attachments.

## Result

The site is [online](https://puntanortedeptos.com/) and the team books, collects and tracks every reservation from one dashboard, with their usual spreadsheet updating itself. It's the same approach I used for the [Ayres Dorados bot and dashboard](/en/projects/panel-reservas/), but here the custom system replaces the spreadsheets as the source of truth.
