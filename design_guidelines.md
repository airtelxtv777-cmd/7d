# Seven Doors Website Design Guidelines

## Design Approach
**Reference-Based Approach** drawing from professional B2B SaaS platforms (Stripe, Twilio, Intercom) combined with the established patterns from ALOT Solutions. This approach suits the business-focused, trust-building nature of communication services while maintaining modern visual appeal.

## Core Design Principles
1. **Professional Trust**: Build credibility through clean design, social proof, and polished visuals
2. **Clear Service Hierarchy**: Each service offering must be immediately scannable and distinct
3. **Conversion-Focused**: Strategic CTA placement with strong visual emphasis
4. **Modern B2B Aesthetic**: Sophisticated gradients, ample whitespace, and refined typography

## Color Palette

**Brand Identity:**
The Seven Doors brand uses a bold red and black color scheme, reflecting energy, professionalism, and modern sophistication.

**Primary Colors:**
- Brand Primary: 0 78% 50% (Seven Doors Red - bold, energetic, professional)
- Brand Secondary: 0 0% 10% (Black accent - strong, modern, sophisticated)

**Gradients:**
- Hero Gradient: Linear from 0 78% 50% (red) to 0 0% 0% (black) (diagonal top-left to bottom-right)
- Card Hover Gradient: Subtle red to black gradient for icon backgrounds
- Icon backgrounds: Gradient from red to black for visual depth

**Neutrals:**
- Dark Mode Background: 240 10% 8%
- Card Background: 240 8% 12%
- Border: 240 8% 20%
- Text Primary: 0 0% 98%
- Text Secondary: 240 5% 70%

**Accent:**
- Success Green: 142 76% 45% (for stats, positive metrics)
- Warning Orange: 25 95% 55% (sparingly for alerts/highlights)

## Typography

**Font Families:**
- Primary: 'Inter' (Google Fonts) - Body text, UI elements
- Headings: 'Poppins' (Google Fonts) - H1-H6, feature titles

**Scale:**
- H1 (Hero): text-6xl md:text-7xl, font-bold, tracking-tight
- H2 (Sections): text-4xl md:text-5xl, font-bold
- H3 (Service Cards): text-2xl md:text-3xl, font-semibold
- Body Large: text-lg md:text-xl, leading-relaxed
- Body: text-base, leading-relaxed
- Small: text-sm

## Layout System

**Spacing Primitives:**
Primary units: 4, 6, 8, 12, 16, 20, 24, 32 (Tailwind scale)
- Component padding: p-6 to p-8
- Section padding: py-16 md:py-24 lg:py-32
- Container max-width: max-w-7xl
- Content max-width: max-w-4xl (for text-heavy sections)

**Grid Systems:**
- Service Cards: grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8
- Benefits: grid-cols-1 md:grid-cols-3 gap-12
- Stats: grid-cols-2 md:grid-cols-4 gap-8
- Testimonials: Single column carousel with navigation

## Component Library

### Navigation
- Fixed header with backdrop blur (backdrop-blur-md bg-background/80)
- Logo left, nav center, CTA button right
- Mobile: Hamburger menu with slide-in drawer
- Height: h-20, padding px-6

### Hero Section
- Full viewport height (min-h-screen) with gradient background
- Two-column layout: 60% content, 40% hero image
- Large hero image showing team collaboration or dashboard mockup
- Headline + subheadline + dual CTAs (primary + outline)
- Floating decorative SVG elements (circles, waves)

### Service Cards
- White border on dark background (border-2 border-white/10)
- Hover: border-primary with subtle scale transform
- Icon: 64x64px in circular container with gradient background
- Title, description, "Learn More" link
- Padding: p-8, rounded-2xl

### Benefits Section
- Alternating image-text layout
- Large emoji/icon (💫, ⏲️, 💰) as visual anchor
- Bold headline with gradient text effect
- Description paragraph
- Supporting image on opposite side

### Client Logos
- Infinite horizontal scroll carousel
- Grayscale logos with hover color transition
- Logo height: h-12 to h-16
- Gap: gap-12 md:gap-16
- Background: Subtle gradient fade at edges

### Statistics Display
- Large numbers (text-5xl font-bold) in gradient colors
- Label below in text-lg
- Vertical dividers between stats
- Hover: subtle scale animation

### Testimonials
- Card-based carousel with navigation dots
- 5-star rating display (gold stars)
- Quote in italic, large text
- Author name and company below
- Auto-rotate every 5 seconds with pause on hover

### CTA Sections
- Full-width gradient backgrounds
- Centered content with max-w-4xl
- Large headline + supporting text + prominent button
- Decorative SVG wave elements at edges

### Blog Preview Cards
- Image thumbnail (aspect-ratio-video)
- Category tag, title, excerpt
- "Read More" link with arrow icon
- Horizontal scroll on mobile, grid on desktop

### Footer
- Four-column layout (Company, Services, Resources, Contact)
- Social media icons with hover effects
- Newsletter signup form
- Copyright and legal links
- Padding: py-16

## Icons
**Library:** Heroicons (CDN)
- Service cards: Solid 64x64 icons
- Navigation: Outline 24x24 icons
- Social: Solid 20x20 icons
- Arrows/UI: Outline 20x20 icons

## Images

**Hero Section:**
- Large hero image: Professional team collaboration or modern dashboard interface mockup (right side, 40% width, rounded corners)
- Alt: "Seven Doors communication platform dashboard"

**Service Cards:**
- Icon illustrations for each service (use gradient-filled SVG backgrounds)

**Benefits Section:**
- Three professional images:
  1. Team collaboration photo (for "Professional Team Assistance")
  2. Customer support representative with headset (for "Instant Support")
  3. Business analytics dashboard (for "Cost Reduction")
- Each image: rounded-2xl, shadow-2xl, aspect-square on mobile, aspect-video on desktop

**Client Logos:**
- 15-20 well-known brand logos (grayscale PNGs, transparent backgrounds)

**Blog Thumbnails:**
- Featured blog images (16:9 ratio, rounded-lg)

## Animations
Use sparingly for professional polish:
- Fade-in on scroll for section reveals (intersection observer)
- Hover scale (scale-105) on service cards and buttons
- Smooth carousel transitions (ease-in-out, 500ms)
- Logo carousel continuous scroll
- Button hover gradient shift
- NO parallax, NO complex scroll effects

## Accessibility
- Maintain WCAG AA contrast ratios (4.5:1 minimum)
- Focus states: ring-2 ring-primary ring-offset-2
- Skip to content link
- ARIA labels for all interactive elements
- Semantic HTML5 structure
- Keyboard navigation support for carousel

## Responsive Breakpoints
- Mobile: base (< 768px) - Single column, stacked layout
- Tablet: md (768px+) - Two-column grids
- Desktop: lg (1024px+) - Full multi-column layouts
- Wide: xl (1280px+) - Contained max-w-7xl with side margins