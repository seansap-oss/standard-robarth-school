---
name: Academic Excellence & Modern Innovation
colors:
  surface: '#f9faf6'
  surface-dim: '#dadad7'
  surface-bright: '#f9faf6'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4f1'
  surface-container: '#eeeeeb'
  surface-container-high: '#e8e8e5'
  surface-container-highest: '#e2e3e0'
  on-surface: '#1a1c1a'
  on-surface-variant: '#414844'
  inverse-surface: '#2f312f'
  inverse-on-surface: '#f0f1ee'
  outline: '#717973'
  outline-variant: '#c1c8c2'
  surface-tint: '#3f6653'
  primary: '#012d1d'
  on-primary: '#ffffff'
  primary-container: '#1b4332'
  on-primary-container: '#86af99'
  inverse-primary: '#a5d0b9'
  secondary: '#785a00'
  on-secondary: '#ffffff'
  secondary-container: '#fdcb52'
  on-secondary-container: '#725500'
  tertiary: '#401b1b'
  on-tertiary: '#ffffff'
  tertiary-container: '#5a302f'
  on-tertiary-container: '#d29895'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#c1ecd4'
  primary-fixed-dim: '#a5d0b9'
  on-primary-fixed: '#002114'
  on-primary-fixed-variant: '#274e3d'
  secondary-fixed: '#ffdf9c'
  secondary-fixed-dim: '#f1c048'
  on-secondary-fixed: '#251a00'
  on-secondary-fixed-variant: '#5b4300'
  tertiary-fixed: '#ffdad8'
  tertiary-fixed-dim: '#f5b7b4'
  on-tertiary-fixed: '#331111'
  on-tertiary-fixed-variant: '#673a39'
  background: '#f9faf6'
  on-background: '#1a1c1a'
  surface-variant: '#e2e3e0'
  forest-deep: '#081C15'
  gold-vibrant: '#FFB703'
  announcement-blue: '#0077B6'
  surface-muted: '#F8F9FA'
  success-green: '#2D6A4F'
typography:
  headline-display:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
  headline-md:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  margin-mobile: 16px
  margin-desktop: 64px
  gutter: 24px
  section-gap: 80px
---

## Brand & Style
The design system bridges the gap between traditional academic prestige and forward-thinking digital innovation. It targets parents, students, and educators who value stability, achievement, and a nurturing environment.

The visual style is **Corporate / Modern** with a focus on **Tonal Layering**. It utilizes structured layouts, professional proportions, and a sophisticated use of brand color to create an interface that feels both institutional and technologically current. The emotional response is one of trust, clarity, and "Standardized Excellence."

## Colors
The palette is rooted in the school's heritage colors, refined for modern accessibility standards. 

- **Primary (Rich Forest Green):** Used for navigation bars, primary buttons, and institutional headings to project authority and growth.
- **Secondary (Bright Yellow/Gold):** Used sparingly as an accent for call-to-action highlights, active states, and decorative elements to symbolize optimism and excellence.
- **Neutral:** A range of cool grays and off-whites are used to define the "Academic" background, ensuring high legibility and a clean canvas.
- **Functional Colors:** A specific 'Announcement Blue' is introduced to differentiate school news and administrative updates from brand-driven content.

## Typography
The typography system uses **Montserrat** for all structural and identity headings to provide an authoritative, geometric weight. **Inter** is utilized for all body copy and UI labels to ensure maximum readability across technical documentation and long-form school messages.

Large display headings should use tighter letter spacing to maintain a "prestige" feel, while body text uses a generous line height (1.5x) to accommodate the informational density common in academic portals.

## Layout & Spacing
This design system employs a **Fixed Grid** model for desktop to maintain a structured, centered look and a **Fluid 4-column Grid** for mobile.

- **Desktop:** 12-column grid with a max-width of 1280px. 
- **Vertical Rhythm:** A strict 8px baseline is used for all internal component spacing. Section-to-section spacing is generous (80px+) to prevent the site from feeling cluttered by the heavy text content.
- **Mobile Reflow:** On mobile, side margins collapse to 16px. Cards and informational blocks stack vertically, with secondary navigation moving into a persistent header or bottom-sheet menu.

## Elevation & Depth
Depth is created through **Tonal Layers** supplemented by **Ambient Shadows**.

The primary surface is white. Secondary information (like sidebars or background sections) uses a `surface-muted` tint. Interactive elements like Cards and Buttons utilize a soft, diffused shadow (Blur: 16px, Opacity: 4% Black) to lift them slightly off the page without appearing "gamified." This subtle lift indicates interactivity while maintaining an institutional gravity.

## Shapes
A **Rounded (0.5rem)** language is applied to all primary containers, cards, and input fields. This softened geometry balances the "strictness" of the Forest Green color and Montserrat typeface, making the institution feel approachable and modern.

Buttons and Chips use a slightly more aggressive `rounded-lg` (1rem) to distinguish them as tactile, interactive objects within the more structured grid.

## Components
- **Primary Buttons:** High-contrast Forest Green backgrounds with white text. On hover, the button shifts slightly in elevation (shadow deepens) rather than color, maintaining brand integrity.
- **Announcement Chips:** Small, high-contrast badges using `announcement-blue`. These appear at the top of cards or in a persistent notification bar for urgent school updates.
- **Institutional Cards:** White surfaces with a 1px `surface-muted` border and subtle shadow. Used for "Founder's Message" and "School Profile" sections to group dense text into digestible chunks.
- **Input Fields:** Clean, minimal outlines that transition to a 2px Primary Green border on focus.
- **Checkboxes/Radios:** Circular/Rounded shapes using the Primary Green for active states, emphasizing the "Standard" nature of the school's processes.
- **Announcement Bar:** A persistent top-level bar in `forest-deep` with `gold-vibrant` text for "Admissions Open" or "Holiday" alerts.