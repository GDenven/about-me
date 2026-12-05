# GDenven Portfolio

A responsive personal portfolio website for Denven Dosip.

## Features

- Modern, responsive layout for desktop, tablet and mobile screens
- Mobile navigation with keyboard and accessibility support
- About, skills and selected projects sections
- Optimized WebP project images and lazy loading for below-the-fold images
- Lightweight vanilla JavaScript; no JavaScript framework required
- Reduced-motion support and visible keyboard focus styles

## Run locally

This is a static website. Open `index.html` in a browser, or serve the project folder with any static web server.

## Project structure

```text
about-me/
├── assets/
│   ├── favicon/
│   └── img/          # Optimized WebP images
├── index.html
├── index.js
├── style.css
└── README.md
```

## Customize

- Update the introduction and social links in `index.html`.
- Update project names, destinations and preview images in the Projects section.
- Add or edit skill tags in the Skills section.
- Replace the portrait at `assets/img/profile-picture.webp` to use a different profile photo.

## Performance notes

- Large portfolio images are resized and converted to WebP to reduce transfer size.
- Project preview images use `loading="lazy"` and `decoding="async"`.
- The profile image is prioritized because it appears in the initial viewport.
- The site uses system fonts and does not require a remote CSS framework.
