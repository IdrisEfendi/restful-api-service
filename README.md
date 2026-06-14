# RESTful API Service — Landing Page

Landing page profesional untuk layanan RESTful API, dibangun dengan HTML, Tailwind CSS CDN, dan JavaScript murni.

## Demo

Buka `index.html` di browser atau akses melalui local server:

```
http://localhost/restful-api-service/
```

## Tech Stack

- **HTML5** — Semantic markup, Open Graph, Twitter Card
- **Tailwind CSS** — CDN via `tailwindcss.com`
- **Vanilla JavaScript** — Tanpa framework, single-file

## Fitur

### Sections
- Hero dengan gradient background dan code preview
- Trusted By — Marquee logo bar (Vercel, Stripe, GitHub, Discord, Twitter)
- How It Works — 3-step onboarding flow
- Features — 6 cards dengan icon dan hover effects
- API Documentation — 4 endpoint examples (GET/POST users, products, orders)
- Language Tabs — Contoh integrasi cURL, Python, Node.js, Go
- API Playground — Interactive editor dengan mock responses
- Pricing — 3 paket (Free, Pro, Enterprise)
- Feature Comparison Table — Tabel detail 8 baris
- Statistics — Animated counters (10M+, 5000+, 99.99%, 100+)
- Testimonials — 3 testimoni dengan avatar dan rating
- FAQ — Accordion interaktif (4 pertanyaan)
- Changelog — Timeline update log (v1.7–v2.0)
- Newsletter — Email signup form
- CTA — Call-to-action banner
- Footer — Navigation, social icons, status indicator

### Interactive Features
- Dark mode toggle (persisted ke localStorage)
- Search bar dengan shortcut `Ctrl+K`
- Copy-to-clipboard pada code blocks dengan toast notification
- Language tab switching pada code samples
- API Playground — pilih method, endpoint, isi body, lihat mock response
- FAQ accordion dengan smooth expand/collapse
- Back to top button (muncul setelah scroll 400px)
- Mobile hamburger menu

### Animations & UX
- Scroll reveal animations (fade up, slide left/right)
- Page section fade-in on scroll
- Marquee logo bar infinite scroll
- Counter animation on scroll
- Loading spinner saat halaman dibuka
- `prefers-reduced-motion` support

### Accessibility
- Skip to content link
- Semantic HTML (`<main>`, `role="tablist"`, `aria-label`)
- Keyboard navigation support
- Screen reader friendly

### Performance
- Single `requestAnimationFrame`-throttled scroll handler
- Cached DOM queries for scroll animations
- Font preconnect (`fonts.googleapis.com`, `fonts.gstatic.com`)
- `rel="noopener noreferrer"` pada external links

## Struktur File

```
restful-api-service/
├── index.html      # Single-file landing page (HTML + CSS + JS)
└── README.md
```

## SEO

- `<title>` dan `<meta description>` optimized
- Open Graph tags (`og:title`, `og:description`, `og:type`)
- Twitter Card meta tags
- Semantic HTML structure
- Proper heading hierarchy (h1 → h2 → h3)

## Browser Support

- Chrome 90+
- Firefox 90+
- Safari 14+
- Edge 90+

## Lisensi

MIT
