    # Synavlia: Concert tickets in Nepal

A front-end-only concert ticketing demo built for a school project. Customers browse concerts and buy QR tickets, organizers list concerts (with their own banner image), and admins approve listings and block accounts.

**Live demo:** `https://<your-username>.github.io/<repo-name>/`

## Demo logins

| Role | Email | Password |
|------|-------|----------|
| Customer | customer@synavlia.com | cust123 |
| Organizer | organizer@synavlia.com | org123 |
| Admin | admin@synavlia.com | admin123 |

## Features

- Home banner carousel and concert cards, filterable by city
- Seat types (General, FanPit, VIP), up to 6 tickets per order, reference-only eSewa / Fonepay / bank payment
- Organizer dashboard: create, edit and cancel concerts, **upload a concert banner**, see seats sold and revenue
- Admin dashboard: approval queue, remove concerts, block users
- Light and dark mode, keyboard-friendly, no build step

## How banner upload works

The organizer picks a JPG, PNG or WebP (at least 600 px wide) in the concert form. The browser crops and compresses it into a home banner (1600x583) and a card image (800x400), then stores both in IndexedDB. Seeded concerts can still use files from `images/` (see `images/README.txt`).

## Run locally

Open `index.html`, or serve the folder: `python3 -m http.server` and visit http://localhost:8000.

## Deploy on GitHub Pages

1. Push this folder to a GitHub repository.
2. Repo **Settings > Pages**, set **Source** to "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Wait a minute, then open the URL shown on that page.

## Limitations (it is a demo)

- There is no server. Accounts, concerts, tickets and uploaded banners live in each visitor's own browser, so an organizer's banner is only visible on that browser.
- Passwords are stored as plain text and payments are not real. Do not enter real credentials.
- Use the "Reset demo data" button in the footer to start over.

## Tech

HTML, CSS and vanilla JavaScript. Fonts: Inter via Google Fonts.
