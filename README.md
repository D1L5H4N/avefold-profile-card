# Dilshan S — Profile Card

A polished, responsive personal profile card implemented as a single self-contained HTML page with embedded CSS and vanilla JavaScript.

![Profile card preview](assets/profile-card-current.png)

## Profile

- **Name:** DILSHAN S
- **Role:** Software Engineer
- **Introduction:** Software developer experienced in building web applications, integrating REST APIs and developing practical AI-powered solutions.
- **Skills:** React.js, Node.js, Python

## Features

- **Theme control:** Light and dark themes, with the selected preference saved in `localStorage`.
- **Skill details:** Each skill badge reveals its description on hover or activation. The interaction supports touch and keyboard use, and keeps the other badges in place.
- **Email actions:** Copy the email address with success or fallback feedback, or open a new email using a `mailto:` link.
- **Professional links:** Direct links to LinkedIn and GitHub.
- **Responsive layout:** Flexible spacing and wrapping for mobile, tablet, and desktop widths, with visible keyboard focus and reduced-motion support.

## Implementation

The page uses semantic HTML, CSS custom properties for consistent themes, and small vanilla JavaScript event handlers for interactions. All page markup, styles, scripts, and the embedded profile portrait are contained in `index.html`.

## Run locally

Open `index.html` in a modern web browser. Clipboard access may depend on browser support and security context; the page provides a fallback message when copying cannot be confirmed.
