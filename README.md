# Treasure Guide

> A pure static resource navigation directory, dark mode, responsive across desktop, mobile and tablet.

🔗 Live site: https://2940866218.github.io/baozang-zhinan/

## Categories

- **Movies & TV**
- **Anime & Manga**
- **Music**
- **Reading**
- **Games**
- **Toolbox**
- **AI**

Around 395 resources are listed. Each entry shows an icon, a short intro and platform / type tags. You can filter by major or sub-category and search within the site.

## Features

- **Pure static**: a single `index.html` with inline CSS / JavaScript — no database, no backend, no sign-up or login, no payment or membership, and no cross-user data.
- **Dedicated detail page**: tapping a card opens a full-page detail view (not a popup), with a smooth back transition animation.
- **Resource entries**: resources with standalone pages provide a direct entry to the target website on the detail page; netdisk-only items are marked as "Netdisk" without retaining the original distribution link.
- **Responsive layout**: default dark theme that adapts to desktop, phone and tablet.
- **Local assets**: icons and the donate QR are packaged with this repository; no external image host or object storage is used.

## Inclusion Criteria

- Not high-definition enough → not included.
- No longer maintained → not included.
- Hidden ads or promotions → not included.
- Pay-only → not included.

## Directory Structure

```
baozang-zhinan/
├── index.html            # Site entry (inline CSS / JS)
└── assets/
    ├── icons/            # App / website icons (local webp)
    └── donate-qr.jpg     # Donate QR code
```

## Run Locally

It is fully static with no build step or dependencies: just open `index.html` directly in a browser. It can also be hosted on any static host (GitHub Pages, Nginx, object storage, etc.).

## Support

If this navigation helps you, feel free to scan the QR code via Alipay. Every bit of support is appreciated 🙏

<p align="center">
  <img src="assets/donate-qr.jpg" alt="Alipay donate QR code" width="240">
</p>
<p align="center">Hard work behind this guide · Alipay support appreciated</p>
