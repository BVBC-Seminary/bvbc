# Bethel Vision Bible College Website

A static 4-page website for Bethel Vision Bible College built with HTML, CSS, and JavaScript — no build tools required.

## Pages

| Page | File | Description |
|------|------|-------------|
| Home | `index.html` | About the college, principal message, mission & vision |
| Academic Programs | `academic.html` | Certificate, diploma, and degree programs |
| Gallery | `gallery.html` | Photo grid with lightbox viewer |
| Contact | `contact.html` | Address, phone, email, map, and inquiry form |

## Preview Locally

**Option 1 — Open directly**

Double-click `index.html` in your file explorer, or open it in any web browser.

**Option 2 — Local server (recommended)**

```bash
cd C:\Users\joker\Projects\bethel-vision-bible-college
python -m http.server 8080
```

Then visit [http://localhost:8080](http://localhost:8080).

## Customizing Content

All placeholder content is marked with `<!-- PLACEHOLDER: ... -->` comments in the HTML files.

### Principal (index.html)

- Replace the principal name: `Rev. Dr. Samuel Adeyemi`
- Swap the photo `src` in the `.principal-photo` section
- Edit the welcome message paragraphs

### Mission & Vision (index.html)

- Update text inside the `.mv-card` elements

### Academic Programs (academic.html)

- Add, remove, or edit `.program-card` blocks
- Update program titles, durations, descriptions, and tags

### Gallery (gallery.html)

- Replace Unsplash URLs with your own photos in `images/gallery/`
- Update `src`, `alt`, and `.gallery-caption` text for each item

### Contact (contact.html)

- Update address, phone numbers, and email addresses
- Replace the Google Maps iframe `src` with your location's embed URL
  (search your address on Google Maps → Share → Embed a map)

### Social Links (all pages, footer)

- Replace `#` in social link `href` attributes with your real profile URLs

## Project Structure

```
bethel-vision-bible-college/
├── index.html
├── academic.html
├── gallery.html
├── contact.html
├── css/
│   └── styles.css
├── js/
│   └── main.js
├── images/
│   └── logo.svg
└── README.md
```

## Hosting

Upload all files to any static hosting provider (GitHub Pages, Netlify, Vercel, or your web host's public folder). No server-side configuration is needed.

## Notes

- The contact form shows a success message on submit but does not send email. To receive messages, connect it to a form service (Formspree, Netlify Forms, etc.) or add a backend.
- Gallery images currently use Unsplash placeholder URLs. Replace them with your own photos for production use.
