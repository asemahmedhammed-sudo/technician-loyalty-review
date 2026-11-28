# Technician Loyalty - Client Design Review

Client review site for the technician loyalty platform, published on GitHub Pages:
https://asemahmedhammed-sudo.github.io/technician-loyalty-review/

## Stages

| Stage | Folder | Status |
| --- | --- | --- |
| 1 · Wireframe & User Flows | `wireframe/` | Completed |
| 2 · UI/UX interactive prototype (admin) | `ui-ux/` | Completed |
| 3 · Technician mobile app (TAB PAY) | `mobile-app/` | Current |

### Stage 3 · Technician app (TAB PAY)

An interactive prototype of the TAB PAY technician app: first sign-in, scanning and installation proof, my requests, wallet and withdrawal, offers, and notifications. Arabic RTL first, with English.

- Showcase page: https://asemahmedhammed-sudo.github.io/technician-loyalty-review/mobile-app/
- App only (full screen): https://asemahmedhammed-sudo.github.io/technician-loyalty-review/mobile-app/prototype/

On desktop the showcase shows the app inside a 390×844 phone frame, with a description, the main journeys, a QR code, and "full screen" and "restart" buttons. On screens 600px wide or less it opens the app full screen directly (add `?frame=1` to keep the showcase page).

## Open it on a phone

1. Scan the QR code on the showcase page, or open the "App only" link above on the phone.
2. iPhone (Safari): tap Share → Add to Home Screen. Android (Chrome): menu ⋮ → Add to Home screen / Install app.
3. Open TAB PAY from the home screen: it runs full screen with its own icon, like an installed app.

## Structure

```
index.html                  Landing page with the project stages
assets/                     Stage preview images for the landing page
wireframe/                  Stage 1
ui-ux/                      Stage 2
mobile-app/
  index.html                Stage 3 showcase (phone frame + side panel)
  prototype/
    index.html              App entry (opens the splash, then sign-in)
    *.dc.html               App screens (258), linked to each other
    support.js              Screen runtime (keep next to the screens)
    manifest.webmanifest    Home-screen install (name, icons, colours)
  assets/
    tabpay-*.svg            Logo, symbol and app icon
    tabpay-app-icon-1024.png
    icon-192.png, icon-512.png, apple-touch-icon.png
    qr-prototype.svg        Static QR code to the app URL
```

All links are relative, so the site works under `/technician-loyalty-review/`.

To preview locally:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/.

## Changes

update change
