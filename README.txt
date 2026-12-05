# Kraken Automotive Transport

## Project Overview

Kraken Automotive Transport is a responsive four-page website for a fictional nationwide vehicle transportation company. 
The site provides information about transport services, coverage areas, pricing information, and a quote request form.

---

## Audience

The primary audience includes:

- Individuals relocating vehicles across the United States
- Military families moving between duty stations
- Car dealerships requiring vehicle transport
- Owners of luxury, classic, or specialty vehicles
- Businesses needing transportation logistics services

---

## Purpose

The purpose of this website is to:

1. Explain available transportation services.
2. Provide coverage and pricing information.
3. Allow users to request transportation quotes.
4. Present information in a clear, accessible, and responsive format.

---

## Priority Tasks

Visitors should be able to:

1. Learn about available transport options.
2. Compare service types and estimated delivery times.
3. Determine whether nationwide coverage is available.
4. Submit a quote request form.

---

## Site Structure

### Home Page
**index.html**

- Company introduction
- Business overview
- Key selling points
- Main navigation

### Services Page
**Services.html**

- Open transport service
- Enclosed transport service
- Expedited transport service
- Figure and caption

### Coverage & Pricing Page
**Coverage.html**

- Coverage information
- Accessible service comparison table

### Request a Quote Page
**Request.html**

- Customer quote request form
- Form instructions
- Required field validation

---

## Design System

### Typography

Primary Font Stack:

```css
Arial, Helvetica, sans-serif
```

### Color Tokens

```css
--primary-color: #0d1b2a;
--secondary-color: #1b4965;
--accent-color: #ff7b00;
--background-color: #f4f6f8;
--surface-color: #ffffff;
```

### Reusable Components

- Navigation menu
- Hero section
- Cards/sections
- Forms
- Buttons
- Footer

---

## Accessibility Features

The website incorporates several accessibility improvements:

- Semantic HTML landmarks
- Accessible navigation structure
- Keyboard-accessible navigation
- Visible focus indicators
- Proper form labels
- Accessible table with caption and headers
- Figure with descriptive caption
- Alternative text on images
- Responsive design for small screens
- Reduced motion support via:

```css
@media (prefers-reduced-motion: reduce)
```

- Current-page indication using:

```html
aria-current="page"
```

---

## Responsive Design

Responsive behavior was implemented using:

- Flexible layouts
- Flexible images
- Mobile-friendly navigation
- Responsive spacing
- CSS media queries

Tested at:

- 320px viewport width
- 768px viewport width
- Desktop resolutions
- 200% browser zoom

---

## SVG Requirement

An original Kraken-themed SVG logo was created and integrated throughout the website to establish 
company branding and satisfy project SVG requirements.

---

## Testing and Findings

### Finding 1

Problem: Navigation links became crowded on smaller mobile screens.

Repair: Added flex-wrap and a stacked navigation layout for smaller viewports.

Retest: Verified navigation remained usable at 320px width.

---

### Finding 2

Problem: Keyboard users needed clearer navigation focus indicators.

Repair: Added a high-contrast `:focus-visible` outline using the site's accent color.

Retest: Confirmed all navigation and form controls display visible focus indicators when tabbing.

---

### Finding 3

Problem: Motion effects could impact users with motion sensitivity.

Repair: Added a `prefers-reduced-motion` media query to disable animations and transitions.

Retest: Verified transitions are removed when reduced-motion preferences are enabled.

---

## Browser Testing

The website was tested in:

- Microsoft Edge

Verified:

- Navigation functionality
- Form usability
- Responsive layouts
- Keyboard accessibility
- Focus indicators
- Image rendering
- Table display
- Reduced-motion support

---

## JavaScript Testing

The site does not require JavaScript to function.

All pages, navigation, content, forms, and styling remain functional with JavaScript disabled.

---

## Assets

### Image

- Vehicle transport image
- Source: Educational/demo use
- Modified for site presentation

### Logo

- Original Kraken-themed SVG logo created for this project.

---

## Sources

### MDN Web Docs

HTML Elements:
https://developer.mozilla.org/en-US/docs/Web/HTML

CSS:
https://developer.mozilla.org/en-US/docs/Web/CSS

Accessibility:
https://developer.mozilla.org/en-US/docs/Learn/Accessibility

Forms:
https://developer.mozilla.org/en-US/docs/Learn/Forms

Tables:
https://developer.mozilla.org/en-US/docs/Learn/HTML/Tables

SVG:
https://developer.mozilla.org/en-US/docs/Web/SVG

Responsive Design:
https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Responsive_Design

---

## AI Disclosure

Microsoft Copilot was used to assist with:

- Accessibility recommendations
- HTML and CSS troubleshooting
- Responsive design suggestions
- Semantic HTML guidance

All implementation, testing, design decisions, verification, debugging, and final code modifications were completed and reviewed by the student.

---

## Code Defense

This project demonstrates:

- Semantic HTML5 structure
- Responsive web design principles
- Accessible forms and navigation
- CSS custom properties (design tokens)
- Reusable UI components
- Progressive enhancement
- Reduced-motion accessibility support
- Mobile-first responsive considerations