# VIP Diamond Barber — Website

A modern, **luxury black-and-gold** website for **VIP Diamond Barber** — a premium barbershop in Ontario, Canada (fades, beards & hot-towel shaves).

Self-contained static site (no build step, no framework), themed to match the shop's gold-on-black logo.

---

## Pages

| Page | File | Purpose |
|------|------|---------|
| **Home** | `index.html` | Services, how it works, about, work gallery, reviews, hours & location |
| **Services** | `services.html` | Full price list + the VIP experience |
| **Book** | `book.html` | Multi-step booking form, FAQ, contact |

### Interactive features
- Sticky header that hides on scroll-down / reveals on scroll-up
- Scroll-reveal animations + animated stat counters
- Gold service marquee, testimonial carousel, photo lightbox, FAQ accordion
- **Multi-step booking form** with a live running total that sums the selected
  services, then composes a ready-to-send **email request** (works with zero backend)
- Floating "Book Now" button, back-to-top, toasts
- Fully responsive + `prefers-reduced-motion` support

---

## Run locally

Plain HTML/CSS/JS — open `index.html`, or serve the folder:

```bash
python -m http.server 5181     # then visit http://localhost:5181
# or: npx serve .
```

---

## Customize

### Contact details
Email / socials live in **`js/main.js`** (`CONFIG`) and each page's header, footer
and JSON-LD. Currently uses the placeholder **booking@vipdiamondbarber.ca** — replace
with the real inbox before launch, and **add a phone number and street address**.

```js
const CONFIG = {
  email:     "booking@vipdiamondbarber.ca",  // where booking requests are sent
  phone:     "",                              // add a number to show phone links
  instagram: "https://www.instagram.com/vip_barber_2025/",
  endpoint:  ""                               // optional POST URL (Formspree / CRM)
};
```

**Booking form:** submitting composes a pre-filled email to `CONFIG.email` — no server
needed. Set `CONFIG.endpoint` to also push requests to a CRM/inbox (e.g. Formspree),
or connect a booking system like Booksy/Fresha.

### Brand & images
- Logo: `assets/logo-mark.png` — the shop's Instagram logo, masked to a clean circle.
- Palette: gold `#E5B84B` on near-black `#0D0D0F` (sampled from the logo).
- Type: *Oswald* (display) + *Inter* (body).
- **Photos** (`assets/photos/`) are pulled from the shop's own Instagram (real cuts) for
  the hero and work gallery. Swap or add more any time by replacing the files.

### Placeholder content to confirm before launch
- **Email, phone and full street address** (currently Ontario, Canada + IG only)
- **Opening hours** (sample Tue–Sun shown)
- **Prices** (sample price list) and **testimonials** (replace with real reviews)

---

## Deploy
Any static host: **Vercel**, **Netlify**, or **GitHub Pages** (Settings → Pages →
deploy from `main` / root). No environment variables required.
