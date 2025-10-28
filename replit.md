# Seven Doors - Messaging & Communication Solutions Website

## Overview
A professional marketing and landing page for Seven Doors, a messaging and communication services company offering Bulk SMS, WhatsApp Business API, Voice Calls, Google Verified SMS, RCS, and Chatbot solutions.

## Recent Changes (October 19, 2024)
- Integrated Seven Doors logo with red and black branding
- Updated entire color scheme from blue/purple to red/black gradient design
- Added fully functional contact form with validation
- Implemented responsive design for all screen sizes
- Added dark mode support with theme toggle

## Project Architecture

### Frontend (React + Vite)
- **Framework**: React with TypeScript
- **Styling**: Tailwind CSS with shadcn/ui components
- **Routing**: Wouter for client-side routing
- **State**: React hooks for local component state
- **Design**: Red and black gradient theme matching Seven Doors branding

### Components
- **Header**: Fixed navigation with logo, menu items, theme toggle
- **HeroSection**: Full-screen hero with gradient background and call-to-action
- **ServicesSection**: Grid of 6 service cards with icons and descriptions
- **BenefitsSection**: Three key benefits with alternating image/text layout
- **ClientLogos**: Animated carousel of trusted client logos
- **StatsSection**: Company statistics with gradient background
- **TestimonialsSection**: Customer testimonials carousel
- **BlogSection**: Latest insights/blog preview cards
- **ContactForm**: Functional contact form with validation
- **CTASection**: Call-to-action section with gradient background
- **Footer**: Multi-column footer with company info and links

### Color Scheme
- Primary: Red (#E63946 - 0 78% 50%)
- Secondary: Black (#1A1A1A - 0 0% 10%)
- Gradients: Red to black for hero, stats, and CTA sections
- Icon backgrounds: Red to black gradient circles

### Key Features
1. **Responsive Design**: Mobile-first approach, works on all devices
2. **Dark Mode**: Toggle between light and dark themes
3. **Contact Form**: 
   - Required fields: Name, Email, Message
   - Optional fields: Phone, Company
   - Client-side validation
   - Success toast notification on submission
   - Currently shows success message (backend integration pending)
4. **Smooth Animations**: Hover effects, transitions, carousel animations
5. **SEO Optimized**: Meta tags, semantic HTML, descriptive titles

## Current Status
✅ Complete landing page design
✅ Logo and branding integrated
✅ All sections implemented and styled
✅ Contact form with validation
✅ Theme toggle (light/dark mode)
✅ Responsive mobile design
✅ E2E tested and verified

## Next Steps (Optional Enhancements)
1. **Backend Integration for Contact Form**:
   - Option A: Send emails via service (SendGrid, Mailgun, etc.)
   - Option B: Store submissions in database
   - Option C: Both email notification + database storage

2. **Content Management**:
   - Add backend to manage blog posts
   - Admin panel for testimonials
   - Dynamic service descriptions

3. **Analytics**:
   - Add Google Analytics or similar
   - Track form submissions and user behavior

4. **Additional Pages**:
   - Individual service detail pages
   - Full blog with article pages
   - About Us page
   - Pricing/Plans page

## User Preferences
- Company: Seven Doors
- Industry: Messaging and communication solutions
- Brand colors: Red and black
- Design inspiration: ALOT Solutions website
- Services: Bulk SMS, WhatsApp Business API, Voice Calls, Google Verified SMS, RCS, Chatbot

## Technical Stack
- Node.js 20
- React 18
- TypeScript
- Vite
- Tailwind CSS
- shadcn/ui components
- Lucide React icons
- Wouter (routing)
- React Query (ready for API integration)

## Development
```bash
npm run dev
```
The application runs on port 5000 (frontend + backend on same port via Vite middleware).
