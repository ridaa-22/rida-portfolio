# Project memory

## Product intent & audience

- Personal portfolio site (Vite + React) showcasing the owner's projects to recruiters/clients.
- Projects section features: **DineIQ Analytics**, **Naqsh Handicraft Store**, and **EventSphere** (MERN event/expo management system — auth, pass management, booth/expo modules, messaging APIs).
- Naqsh is a live WordPress/WooCommerce store hosted on Hostinger (`blue-antelope-293074.hostingersite.com`) — repo link intentionally removed; treat as external URL, no credentials.
- EventSphere links: live demo on Vercel, source on GitHub (`ridaa-22/EventSphereProject`) — external URLs, no credentials.

## Brand personality & voice

- Professional, polished portfolio tone; concise project descriptions highlighting full-stack capabilities.
- "Online Aptitude Test System" and "React & ASP.NET Core CRUD Apps" cards were intentionally removed at user request — do not re-add.

## Visual design & UX direction

- Project cards: dark styling, thumbnail image, description, tech-stack badges, and action buttons.
- Live/external URLs use an external-link icon (per Naqsh "Live Site" button); keep pattern consistent for future live-site-only cards.
- Buttons pair Live Demo / Source Code where both exist; Naqsh intentionally has only "Live Site".

## Decisions, constraints & rationale

- Naqsh: "Source Code" button replaced with "Live Site" (external-link icon, Hostinger URL); GitHub link removed since it's a live WordPress/WooCommerce store, not a repo.
- Tech stack badges for EventSphere: MongoDB, Express.js, React, Node.js.
- Typechecking and production build verified passing after card changes.

## Open questions & assumptions

- Project data appears centralized in a data array; assume future project edits happen there.
- Assumed card order: DineIQ, Naqsh, EventSphere.
- Naqsh may benefit from WordPress/WooCommerce stack badges — not yet confirmed.