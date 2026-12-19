# Project memory

## Product intent & audience

- Personal portfolio site (Vite + React) showcasing the owner's projects to recruiters/clients.
- Projects section currently features: **DineIQ Analytics**, **Naqsh Handicraft Store**, and **EventSphere** (MERN event/expo management system — auth, pass management, booth/expo modules, messaging APIs).
- EventSphere links: live demo on Vercel, source on GitHub (`ridaa-22/EventSphereProject`) — treat as external URLs, no credentials.

## Brand personality & voice

- Professional, polished portfolio tone; concise project descriptions highlighting full-stack capabilities.
- "Online Aptitude Test System" and "React & ASP.NET Core CRUD Apps" cards were intentionally removed at user request — do not re-add.

## Visual design & UX direction

- Dark card styling used for project cards; each card has a thumbnail image, description, tech-stack badges, and Live Demo / Source Code buttons.
- New cards should match existing card pattern: title, description, stack badges, two action buttons, and a thematically fitting thumbnail (EventSphere uses an expo/event image).

## Decisions, constraints & rationale

- Tech stack badges for EventSphere: MongoDB, Express.js, React, Node.js.
- Typechecking and production build verified passing after project-card changes.

## Open questions & assumptions

- Project data appears centralized in a data array; assume future project edits happen there.
- Assumed card order: DineIQ, Naqsh, EventSphere.