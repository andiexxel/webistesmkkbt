---
name: Institutional Excellence
colors:
  surface: '#fbf9f8'
  surface-dim: '#dbd9d9'
  surface-bright: '#fbf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3f3'
  surface-container: '#efeded'
  surface-container-high: '#eae8e7'
  surface-container-highest: '#e4e2e2'
  on-surface: '#1b1c1c'
  on-surface-variant: '#44474e'
  inverse-surface: '#303030'
  inverse-on-surface: '#f2f0f0'
  outline: '#74777f'
  outline-variant: '#c4c6cf'
  surface-tint: '#465f88'
  primary: '#000a1e'
  on-primary: '#ffffff'
  primary-container: '#002147'
  on-primary-container: '#708ab5'
  inverse-primary: '#aec7f6'
  secondary: '#735c00'
  on-secondary: '#ffffff'
  secondary-container: '#fed65b'
  on-secondary-container: '#745c00'
  tertiary: '#090b0c'
  on-tertiary: '#ffffff'
  tertiary-container: '#1f2223'
  on-tertiary-container: '#87898a'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d6e3ff'
  primary-fixed-dim: '#aec7f6'
  on-primary-fixed: '#001b3d'
  on-primary-fixed-variant: '#2d476f'
  secondary-fixed: '#ffe088'
  secondary-fixed-dim: '#e9c349'
  on-secondary-fixed: '#241a00'
  on-secondary-fixed-variant: '#574500'
  tertiary-fixed: '#e1e3e4'
  tertiary-fixed-dim: '#c5c7c8'
  on-tertiary-fixed: '#191c1d'
  on-tertiary-fixed-variant: '#454748'
  background: '#fbf9f8'
  on-background: '#1b1c1c'
  surface-variant: '#e4e2e2'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-md:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-sm:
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
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
  caption:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1200px
  gutter: 24px
  margin-mobile: 16px
  section-padding: 80px
---

## Brand & Style
The design system is anchored in the principles of academic rigor, professional readiness, and institutional reliability. It serves a vocational high school environment where the goal is to bridge the gap between traditional education and modern industry standards. 

The aesthetic follows a **Corporate / Modern** direction. It prioritizes clarity and structure to instill confidence in parents and prospective students. High-quality whitespace is used to signify a clean, organized learning environment, while the interplay of navy and gold evokes a sense of prestige and achievement. The interface avoids unnecessary decorative flourishes, focusing instead on information hierarchy and ease of navigation for key tasks like registration and curriculum exploration.

## Colors
The palette is built on a foundation of "Academic Navy" and "Excellence Gold." 

- **Primary (Navy):** Used for headers, navigation, and primary branding elements to convey stability and authority.
- **Secondary (Gold):** Reserved for highlights, badges of merit, and critical call-to-action buttons. It should be used sparingly to maintain its impact.
- **Surface & Backgrounds:** The design utilizes a "Pure White" (#FFFFFF) for main content areas to maximize readability, with "Off-White" (#F8F9FA) used for section alternating to define structure without adding visual noise.
- **Status & Feedback:** Standard semantic colors (success green, error red) should be desaturated to match the professional tone of the primary palette.

## Typography
This design system employs a dual-typeface strategy to balance modern energy with functional clarity.

- **Headlines (Montserrat):** Chosen for its geometric confidence. Headlines should use a bold weight to command attention and emphasize the school's heritage and future-facing outlook.
- **Body & UI (Inter):** A systematic sans-serif that ensures maximum legibility for technical descriptions of vocational programs and administrative information.
- **Hierarchy:** Large display type is reserved for hero sections (e.g., "Building Future Professionals"). Sub-headers use the Primary Navy color to anchor the reader's eye.

## Layout & Spacing
The layout follows a **Fixed Grid** model for desktop to maintain an institutional, structured feel, transitioning to a fluid model for mobile devices.

- **Grid:** A 12-column grid is used for desktop (1200px max-width). Vocational program cards (TKR, TKJ, etc.) should be laid out in a 2 or 4-column configuration depending on importance.
- **Rhythm:** An 8px base unit governs all spacing. Section vertical padding is generous (80px) to allow the content to breathe and prevent the academic information from feeling overwhelming.
- **Mobile Adaptation:** On mobile, the 12-column grid collapses to a single column. Margins are reduced to 16px to maximize screen real estate for text-heavy vocational descriptions.

## Elevation & Depth
Depth is conveyed through **Tonal Layers** and **Low-contrast Outlines** rather than heavy shadows. This maintains a clean, professional "flat-plus" aesthetic.

- **Surfaces:** Use subtle light-gray borders (1px) to define cards and containers.
- **Shadows:** When necessary (e.g., for hovering over a vocational program card), use a very soft, high-diffusion shadow: `0 4px 20px rgba(0, 33, 71, 0.08)`. The shadow color should be tinted with the Primary Navy to keep the UI cohesive.
- **Interactive Depth:** Buttons should feel "solid." On click, a slight scale reduction (98%) is preferred over complex shadow changes to maintain the professional tone.

## Shapes
The shape language is **Soft (Level 1)**. This subtle rounding (4px - 8px) takes the edge off the institutional navy blue, making the school appear modern and approachable while retaining a sense of structured discipline.

- **Standard Elements:** Buttons and input fields use a 4px radius.
- **Feature Elements:** Program cards and image containers can use a larger 8px radius (rounded-lg) to distinguish them as content blocks.
- **Avatars/Icons:** Use circular containers for student/teacher portraits to provide a friendly counterpoint to the rectangular grid.

## Components
- **Buttons:**
    - *Primary:* Solid Navy background with White text. For the "Register Now" CTA, use the Gold background with Navy text to ensure high visibility.
    - *Secondary:* Navy outline with transparent background.
- **Vocational Program Cards:** These are the centerpiece. They should feature a top-aligned icon or image, a Montserrat bold heading (e.g., "TKJ"), and a brief Inter body description. Use a 1px border that darkens on hover.
- **Chips/Badges:** Use small, pill-shaped badges for program tags (e.g., "Accredited A"). Use a light tint of the Primary Navy for the background and dark Navy for the text.
- **Input Fields:** Clean, rectangular fields with a 1px Slate border. Labels should be small and uppercase using the `label-md` style.
- **Lists:** For curriculum details, use custom checkmark bullets in Gold to signify value and quality.
- **Navigation:** A clean top-bar with the school logo on the left and primary navigation links in Navy. The "Registration" CTA should be a distinct button within the nav bar.