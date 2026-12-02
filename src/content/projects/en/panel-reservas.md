---
title: "Booking bot and dashboard | Ayres Dorados"
summary: "A Python bot that checks Todo Alojamiento bookings against the hotel's Google Sheets grid every hour, fills in what's missing and flags overbookings, plus a real-time /admin dashboard for the front desk."
category: client
order: 2
image: ../../../assets/projects/panel_reservas.png
galleryNote: "Screenshots use sample data."
gallery:
  - src: ../../../assets/projects/gallery/ad_alertas.png
    caption: "Bot alerts by level, with what to do in each case and a log of who saw it and who resolved it."
  - src: ../../../assets/projects/gallery/ad_noche.png
    caption: "An overbooked night in detail: who is in each room, who has no room assigned and what goes to an apartment."
  - src: ../../../assets/projects/gallery/ad_ingresos.png
    caption: "Today's arrivals: how much to collect from each guest on arrival, with payment status and a PDF sheet."
  - src: ../../../assets/projects/gallery/ad_hoy.png
    caption: "Today: tonight's occupancy, arrivals, departures and the bot's status."
  - src: ../../../assets/projects/gallery/ad_reportes.png
    caption: "Reports: occupancy, estimated revenue, average rate and booking sources."
highlight: "Catches overbookings every hour"
role: "Full design and development: bot, API, dashboard and server"
technologies: ["Python", "FastAPI", "SQLite", "React", "Astro", "Google Sheets API", "Playwright", "Node.js", "Nginx", "systemd"]
website: "https://www.ayresdorados.com/"
---

## The challenge

Ayres Dorados sells its 20 rooms through Todo Alojamiento (the booking engine that distributes availability to the different platforms), but the front desk runs the hotel from a Google Sheets grid filled in by hand. When the two didn't match, bookings ended up without a room, got entered twice or, worst case, there were more guests than rooms. Checking it meant going through spreadsheets one by one.

## What I did

A system that does that check on its own and shows it in a dashboard inside the hotel's website.

- **A bot that runs every hour**, from 7 am to 11 pm: it pulls bookings from the official Todo Alojamiento API, downloads the grid from Drive and compares them day by day, counting the two apartments the hotel uses as extra capacity.
- **Automatic grid updates**: anything sold but missing from Drive is written only into free cells, highlighted in green. It never deletes or overwrites anything.
- **Leveled alerts**: overbookings, bookings with no room, cancellations still on the grid, and name or date mismatches, with a daily summary by email and in the spreadsheet itself.
- **An /admin dashboard** on [ayresdorados.com](https://www.ayresdorados.com/), with login and two roles (front desk and admin):
  - **Today**: tonight's occupancy, arrivals, departures and the bot's status.
  - **Alerts**: each one can be marked as reviewed or resolved, and who did it is logged.
  - **A monthly calendar** color-coded by occupancy (normal, using apartments, overbooked); tapping a day shows who is in each room and each apartment.
  - **Arrivals & payments**: who arrives each day and how much to collect, with total, recorded payments, balance and payment status (unpaid, deposit, paid), plus a printable sheet per booking for the front desk.
  - **Bookings** with search, **reports** on revenue, average rate and booking source, and a full **history** for the admin.
  - **Live notifications**: the dashboard checks every minute and, if the bot found something new, plays a sound and shows a browser notification.

## Architecture

![Diagram: Todo Alojamiento and its extranet feed the Python bot, which reads and writes the Google Sheets grid, sends a daily summary and stores every run in SQLite; the /admin dashboard reads that data through Nginx and FastAPI.](../../../assets/projects/diagrams/bot-arquitectura-en.svg)

The bot and the dashboard are decoupled: the bot writes what it found on each run to SQLite, and the API only reads it and logs what the front desk does. If the dashboard goes down, the checks keep running; if the bot fails, the dashboard shows it in red.

## Technical decisions

- **Read-only on Todo Alojamiento.** The bot uses the PMS API (OTA XML) with queries that leave no marks in the system. If the API fails, a Playwright robot downloads the listing from the extranet, pausing like a person would and reusing the session.
- **Google Sheets stays the front desk's tool.** The bot writes through the official API with a service account, cell by cell, without changing how the hotel works.
- **Simulation mode.** Before writing to the real spreadsheet, the bot ran reporting what it would fill in, so the rules could be validated on real data with no risk.
- **A small, self-contained backend.** FastAPI with SQLite, listening only on `127.0.0.1` behind Nginx. HMAC-signed session cookies, a 10-minute lockout after 5 failed attempts, and no public API docs.
- **The dashboard is a React island** inside the Astro site I had already built for the hotel: it adds no weight to the public pages and isn't indexed.
- **Everything runs on the VPS with systemd**: a timer for the bot (with a random delay so it never hits the API at the same second), a service for the API, and an optional one for WhatsApp notifications with Node.js.

## Result

The front desk sees on one screen what used to require cross-checking two systems, knows what to collect from each guest on arrival, and overbookings are caught within the hour they appear, not on the day the guest arrives.
