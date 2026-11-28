# TAB PAY - Client Design Review

Client review site for the technician loyalty platform, published on GitHub Pages:
https://asemahmedhammed-sudo.github.io/technician-loyalty-review/

## Stages

| Stage | Folder | Status |
| --- | --- | --- |
| 1 · Wireframe & User Flows | `wireframe/` | Completed |
| 2 · UI/UX interactive prototype (admin) | `ui-ux/` | Completed |
| 3 · Technician mobile app (TAB PAY) | `mobile-app/` | In review |
| 4 · Brand identity (TAB PAY logo) | `brand/` | In review |

### Stage 3 · Technician app (TAB PAY)

An interactive prototype of the TAB PAY technician app: first sign-in, scanning and installation proof, my requests, wallet and withdrawal, offers, and notifications. Arabic RTL first, with English.

- Showcase page: https://asemahmedhammed-sudo.github.io/technician-loyalty-review/mobile-app/
- App only (full screen): https://asemahmedhammed-sudo.github.io/technician-loyalty-review/mobile-app/prototype/

On desktop the showcase shows the app inside a 390×844 phone frame, with a description, the main journeys, a QR code, and "full screen" and "restart" buttons. On screens 600px wide or less it opens the app full screen directly (add `?frame=1` to keep the showcase page).

### Stage 4 · Brand identity

The TAB PAY logo identity: primary logo, Arabic and stacked versions, the symbol and its idea, colour versions, app icon, splash screen and usage rules, with the logo files to download (SVG, PNG and a ZIP).

- Page: https://asemahmedhammed-sudo.github.io/technician-loyalty-review/brand/

The system name in stages 1 and 2 is TAB PAY. MK KASHIYAMA stays only where it is the product brand (items, factory labels).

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
brand/
  index.html                Stage 4 brand identity page
  files/                    Logo files (SVG, PNG, ZIP)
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
