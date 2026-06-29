# Hearthline Homes &#8212; Custom Home Builder Landing Page

A polished, fully responsive marketing site for a fictional design-build home builder. The page is conversion-focused around a single action &#8212; **call to book an appointment** &#8212; and leads with the firm's headline proof point: **2,000+ homes built since 2004**.

**Live demo:** https://eduardo2008af-cpu.github.io/hearthline-homes/

## Highlights

- **Pure-canvas 3D hero** &#8212; an animated perspective wireframe (no libraries, ~60 lines of vanilla JS) gives the hero real depth and motion.
- **Call-to-appointment focus** &#8212; `tel:` call CTAs in the nav, hero, process, and footer, a large tappable phone number, and a "Request a callback" form.
- **Depth & motion** &#8212; layered glass cards, soft multi-layer shadows, hover lift/zoom, scroll-reveal animations, and a masonry project gallery.
- **Fully responsive** &#8212; desktop, tablet, and phone layouts, with an icon-only call button and slide-down menu on mobile.
- **Zero dependencies, zero build** &#8212; one self-contained `index.html`. Just open it.

## Sections

Sticky nav &#183; Hero (3D wireframe + headline stat) &#183; Stats band &#183; Services &#183; Project gallery &#183; Process (call &#8594; plan &#8594; build) &#183; Appointment (phone + callback form) &#183; Footer.

## Tech

- Semantic **HTML5**, modern **CSS** (grid, flexbox, custom properties, `backdrop-filter`, CSS columns masonry, media queries)
- **Vanilla JavaScript** &#8212; Canvas 2D wireframe animation, `IntersectionObserver` scroll reveals, mobile menu, demo form handling
- **Inter** via Google Fonts; inline SVG icons (Lucide-style); photography from Unsplash

## Run locally

```bash
# any static server, e.g.
python3 -m http.server 5500
# then open http://localhost:5500
```

Or just open `index.html` in a browser.

## Notes

The visual design was first prototyped in Framer, then **hand-coded from scratch** as this dependency-free static site. All brand details (name, phone number, license, "2,000 homes" stat) are fictional, for portfolio/demonstration purposes.

## License

MIT &#8212; see [LICENSE](LICENSE).
