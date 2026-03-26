# CloudVault — Cloud Storage Landing Page

## Concept & Vision

CloudVault is a premium cloud storage service that emphasizes security, speed, and simplicity. The landing page feels like stepping into a calm, high-tech control room — dark, confident, with strategic bursts of electric blue that pulse with data activity. It communicates "your data is safe with sophisticated technology" without being cold or corporate.

## Design Language

### Aesthetic Direction
Dark mode tech aesthetic with depth layers — glass morphism panels floating over subtle gradient backgrounds, glowing accent borders, and soft ambient animations that suggest active data flowing securely.

### Color Palette
- **Primary Background**: `#0a0e17` (deep space blue-black)
- **Secondary Background**: `#131b2e` (elevated panels)
- **Surface/Cards**: `rgba(255, 255, 255, 0.03)` with blur
- **Primary Accent**: `#00d4ff` (electric cyan — security/speed)
- **Secondary Accent**: `#7c3aed` (violet — premium features)
- **Success**: `#10b981` (emerald — confirmations)
- **Text Primary**: `#f1f5f9`
- **Text Secondary**: `#94a3b8`

### Typography
- **Headings**: "Plus Jakarta Sans" (700, 800) — geometric, modern, confident
- **Body**: "Plus Jakarta Sans" (400, 500)
- **Monospace accents**: "JetBrains Mono" for stats/numbers

### Spatial System
- Base unit: 8px
- Section padding: 120px vertical
- Container max-width: 1200px
- Card border-radius: 16px
- Button border-radius: 8px

### Motion Philosophy
- Subtle floating animations on hero illustration elements
- Staggered fade-up on scroll for sections (100ms delays)
- Glowing pulse on CTA buttons
- Hover: scale(1.02) with shadow lift on cards
- Number counters animate on scroll-into-view

### Visual Assets
- **Icons**: Phosphor Icons (duotone style) — consistent weight, tech feel
- **Hero**: Abstract 3D-ish isometric storage server illustration (CSS/SVG)
- **Decorative**: Subtle grid pattern overlay, floating geometric shapes, gradient orbs

## Layout & Structure

### Sections (top to bottom)
1. **Navigation** — Sticky, glass-morphism background on scroll, logo + nav links + CTA button
2. **Hero** — Large headline, subtext, dual CTAs, floating isometric cloud/server illustration with ambient animation
3. **Features Grid** — 3x2 grid of feature cards with icons, subtle glass effect, hover lift
4. **How It Works** — 3-step horizontal timeline with connecting line, numbered badges
5. **Security Section** — Split layout: stats on left (animated counters), feature list on right with shield iconography
6. **Pricing** — 3-tier cards (Free, Pro, Enterprise), middle tier highlighted as "Most Popular", feature checklists
7. **Testimonials** — Horizontal scroll or grid of user quotes with avatar, name, role
8. **CTA Section** — Final conversion push with gradient background, bold headline, email input + button
9. **Footer** — Logo, link columns (Product, Company, Resources, Legal), social icons, copyright

### Responsive Strategy
- Desktop: Full layouts as described
- Tablet (< 1024px): 2-column grids, reduced spacing
- Mobile (< 768px): Single column, stacked elements, hamburger nav

## Features & Interactions

### Navigation
- Logo on left, nav links center, "Get Started" button right
- On scroll > 50px: background becomes solid glass with blur
- Mobile: hamburger icon reveals slide-down menu

### Hero Section
- Headline with gradient text effect on key word
- Two CTAs: Primary "Start Free Trial" (filled), Secondary "Watch Demo" (ghost)
- Hero illustration: CSS/SVG isometric cloud with server stacks, subtle float animation

### Feature Cards
- Each card: icon (48px), title, description
- Hover: card lifts with increased glow, icon color intensifies
- Features: End-to-End Encryption, 99.99% Uptime, Lightning Sync, Unlimited Devices, Smart Organization, 24/7 Support

### How It Works
- Steps: 1. Create Account → 2. Install Apps → 3. Start Syncing
- Each step has icon, title, description
- Connecting line animates on scroll

### Security Section
- Stats: "2B+ Files Stored", "256-bit AES", "Zero Data Breaches", "SOC 2 Certified"
- Stats animate counting up when scrolled into view
- Feature badges with check icons

### Pricing
- Tiers: Free (10GB), Pro ($9.99/mo, 2TB), Enterprise (Custom)
- Pro tier: elevated with border glow, "Most Popular" badge
- Toggle for monthly/annual (annual shows discount)
- CTA buttons on each tier

### Testimonials
- 3 user cards with quote, avatar (Unsplash), name, company
- Subtle card hover effect

### Final CTA
- Email input with validation (requires @ and .)
- "Get Early Access" button
- Success state: input transforms to "You're on the list!" message

### Footer
- 4 link columns
- Social icons: Twitter/X, LinkedIn, GitHub, Discord
- Hover: links shift color to accent

## Component Inventory

### Button (Primary)
- Default: `#00d4ff` background, `#0a0e17` text, subtle glow
- Hover: brightness increase, stronger glow, scale(1.02)
- Active: scale(0.98)
- Disabled: 50% opacity, no hover effects

### Button (Ghost)
- Default: transparent, `#00d4ff` border, `#00d4ff` text
- Hover: `#00d4ff` background at 10% opacity
- Active: scale(0.98)

### Feature Card
- Glass background with 1px border at 10% white
- Icon in accent color
- Hover: translateY(-4px), shadow increase, border brightens

### Pricing Card
- Standard: same glass treatment
- Highlighted: gradient border, "Popular" badge, slightly larger scale

### Input Field
- Dark background (`#131b2e`), light border
- Focus: border becomes `#00d4ff`, subtle glow
- Error: border becomes `#ef4444`, error message below

### Navigation
- Transparent initially
- Scrolled: glass background with blur
- Mobile menu: full-width dropdown with staggered link animations

## Technical Approach

- Single HTML file with embedded CSS and vanilla JavaScript
- CSS custom properties for theming
- Intersection Observer API for scroll-triggered animations
- No external frameworks — pure HTML/CSS/JS
- Google Fonts loaded via link tags
- Phosphor Icons via CDN
