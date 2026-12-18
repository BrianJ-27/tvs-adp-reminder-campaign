# The Vitamin Shoppe: Auto Delivery Reminder Email

A transactional email that reminds Auto Delivery subscribers about their next shipment. It's hand-coded in **HTML and inline CSS** with live text, nested tables, a tap-to-open mobile menu and full **dark mode** support, and it was tested for consistent rendering across email clients (including Outlook) with **Litmus**.

**[View the live preview →](https://tvs-adp-reminder-campaign.netlify.app/)**

<p>
  <img src="screenshots/desktop-hero.png" alt="Desktop view of the Auto Delivery reminder email" width="480">
  &nbsp;
  <img src="screenshots/mobile.png" alt="Mobile view with the collapsed navigation menu" width="270">
</p>

---

## Overview

This email tells a subscriber when their next order ships and helps them act on it. They can manage the subscription, switch to in-store pickup, review the items and totals in their order, and shop for more. Because it's transactional, the content has to stay readable and correct in every inbox, on every screen and in light or dark mode.

## Tech stack

| Tool | Used for |
| --- | --- |
| **HTML (XHTML 1.0 Transitional)** | Table-based layout that holds up in Outlook, Gmail, Apple Mail, Yahoo and others |
| **CSS** | Inline styles plus embedded media queries and dark-mode rules |
| **VML** | Microsoft Office markup so Outlook for Windows renders the hero correctly |
| **Litmus** | Rendering checks across email clients and devices |

## How it's built

### Live text instead of images
Headlines, the greeting, the order table and the buttons are real HTML text styled with Lato (with web-safe fallbacks), not pictures of text. The email stays readable with images turned off, works with screen readers and scales on mobile.

### Mobile menu with no JavaScript
Email clients don't run JavaScript, so the mobile navigation uses the **checkbox hack**. A hidden checkbox and its `<label>` act as the hamburger button, and CSS shows or hides the menu with `:checked`:

```css
*[id]#em_drop_mh:checked ~ #nav_menu_mh { /* show the menu */ }
```

Clients that can't support it fall back to the plain desktop link bar.

### Dark mode
- `<meta name="color-scheme" content="light dark">` tells supporting clients the email is ready for dark mode.
- A `@media (prefers-color-scheme: dark)` block swaps colors for Apple Mail and other clients that support it.
- Light panels use `#fffffe` in place of pure white, so clients that force their own dark colors don't invert them badly.
- Outlook-only `.keep-white` and `.keep-black` classes use `mso-style-textfill` gradient fills to keep text colors fixed when Outlook applies its own dark mode.

### Outlook and client fixes
- MSO conditional comments and a VML `v:rect` with a `v:fill` background keep the hero's background image in Outlook for Windows.
- Outlook-specific font sizes are set in points.
- Fixes stop Apple Mail and Gmail from turning dates, addresses and phone numbers into blue links (`x-apple-data-detectors`, `format-detection`).
- Yahoo and AOL get their own fixes.
- Several breakpoints (32.5em, 520px, 23.125em and an iPad range) fine-tune the layout on phones and tablets.

## Accessibility

- `lang="en"` on the document and a wrapper set to `dir="ltr"`
- Layout tables carry `role="none"`, so screen readers skip the table structure and read the content in order
- Landmark roles (`banner`, `main`, `contentinfo`) and real headings (`h1`, `h2`) for easy navigation
- Descriptive `alt` text on every image
- Font sizes set in `em` with a `min(16px, 1rem)` base, so the email respects the reader's text size settings

## Project structure

```
tvs-adp-reminder-campaign/
└── index.html   # The complete email: markup, embedded styles and dark mode rules
```

Images are hosted on the brand's CDN, as they would be in a real send.

## What this project shows

- Production-grade transactional email development
- Dark mode support across Apple Mail, Gmail and Outlook
- An interactive mobile menu built with CSS only
- Accessible email markup: roles, landmarks, headings and live text
- Cross-client QA with Litmus

---

*The Vitamin Shoppe name, logo and imagery belong to their owner. The customer, order and address details are sample data. This repository is shared as a portfolio sample.*
