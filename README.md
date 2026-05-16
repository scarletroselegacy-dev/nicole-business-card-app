# Nicole Lockwood — Business Card App

A small, installable web app Nicole keeps on her phone for in-person networking. Holds her business cards, shares them via QR (vCard), and captures other people's details back into her contacts.

## What's inside

- Two cards — Nicole Lockwood (personal rebrand) and Lockwood Advisory (business rebrand)
- Tap a card to flip and inspect
- **Show QR** — generates a vCard QR. The person scans it with their phone camera; their device offers to add Nicole's contact in one tap.
- **Capture** — three ways to capture someone else's details:
  1. Scan their QR (live camera, jsQR decoding)
  2. Scan their printed card (planned for the next build)
  3. Manual entry with a "where did we meet" note

All captured contacts are turned into `.vcf` files the phone offers to save to Contacts.

## How it's built

Single-file static web app. No build step, no dependencies to install — `index.html` plus an `assets/` folder of images. Loaded libraries (QR generation, QR scanning) come from public CDNs.

- `index.html` — the entire app (HTML, CSS, JavaScript inline)
- `assets/` — card images and background textures

## How it deploys

Connected to Cloudflare Pages. Every push to `main` auto-deploys. No build command needed (it's static).

## Built for

Nicole Lockwood · Lockwood Advisory · 2026
