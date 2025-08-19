
# Pacific Pop Fest — Mockup & Design Rationale (Pop)

**Chosen musical style:** Pop

## Mockup overview
The site uses four key templates: **Home**, **Programming**, **Ticketing**, and **Contact**. The visual structure is consistent: a sticky, translucent nav; a bold hero area (home only) with call to action; modular grid cards; and a footer with a **sponsor marquee**. The mockup emphasizes clarity, motion, and color in line with pop music’s energetic, polished aesthetic.

### Layout
- **Header/Nav:** Left-aligned logo lockup with festival name; primary links to the four pages. On mobile, the nav collapses into a toggle menu.
- **Home – Hero:** Full-bleed image with dark overlay to ensure text contrast. Centered stack: title, dates/venue, the **revised call to action**, and a primary “Get Tickets” button. This area applies a “float in” entrance animation to create excitement on load.
- **Home – Highlights:** Three-card grid for Headliner, Local Talent, and Food & Makers. Cards adopt a rounded, elevated “tile” aesthetic, echoing pop album art.
- **Home – Info Panels:** Two-panel grid: (1) embedded Google Map for the venue; (2) newsletter sign-up form.
- **Programming:** A simple vertical rhythm with day headings (Fri/Sat/Sun) and time–event rows in a two-column grid for quick scanning.
- **Ticketing:** A three-up pricing grid with differentiated borders on hover and a linear gradient for primary actions.
- **Contact:** Two-column layout with a form on the left and key contacts/socials on the right.

### Color scheme
- **Midnight Navy** `#0B1026` — background and brand base; sets a night-show mood.
- **Stage Card** `#12183A` — card surfaces; lifts content from the background.
- **Warm White** `#F7F8FA` — primary text for high contrast.
- **Soft Periwinkle** `#C9D0FF` — secondary text/muted labels.
- **Electric Pink** `#FF3EA5` & **Neon Cyan** `#00E5FF` — dual **pop gradients** for accents and CTAs. These hues are saturated and contemporary, signaling pop energy.
- **Sunlit Accent** `#FFD166` — sparing highlight for badges or micro-accents.

### Typography
- **Web font:** Poppins (Google Fonts), a geometric, friendly sans that pairs well with bold accent colors and suits pop branding.
- **Scale:** Responsive clamp on page titles; 1.125–1.25rem body on large screens to improve legibility in low light conditions common at events.

### Imagery
Hero and highlight photography show **crowds, performers, and food trucks**—core pillars of the festival experience—and meet the requirement of at least **five images** across the site. Images are chosen with high contrast and warmth to complement the gradient accents.

### Branding & Logo
The logo is a simple, scalable **SVG**: a gradient “equalizer” motif beside the wordmark. It works well on dark backgrounds, exports crisply, and keeps file size minimal. The gradient mirrors the accent palette to reinforce identity.

### Motion
Two CSS animations bring liveliness without distraction:
1. **floatIn** on hero content for a subtle entrance.
2. **marquee** on sponsor logos for ambient movement and visibility.
Micro-interactions (button hover, card shadows) add polish.

### Accessibility
- Color choices target **WCAG AA** contrast on dark backgrounds.
- Semantic HTML and clear focus states (via visible outlines) are preserved.
- Large tap targets and responsive grids support mobile users.

### Responsiveness
Grids collapse from three columns to two and then one as screens narrow. The nav becomes a toggleable overlay at small widths. Images maintain aspect with `object-fit: cover`.

### Sponsors
Required sponsors are displayed in the footer marquee:
- Government of Canada
- Government of British Columbia
- City of Vancouver
Plus three private sponsors (brand stand-ins): Granville Brewing Co., West Coast Coffee Roasters, Lighthouse Tech.

### Call to Action (revised)
> Music to your ears.
Embrace cultural diversity!
Come to Pacific Pop Fest, where you’ll discover international artists to watch, delicious local food to eat, and a growing community that deserves your support.

This corrected copy appears **prominently on the Home hero**, meeting the brief.

### Why these choices work
Pop is **bold, polished, and welcoming**. The gradient accents, rounded cards, and clean sans-serif typography project that vibe. The layout prioritizes conversion (ticket button in hero and pricing grid) while supporting discovery (programming list, map embed). The design is modern yet achievable with a single **`style.css`** and no heavy frameworks—ideal for quick deployment to shared hosting.
