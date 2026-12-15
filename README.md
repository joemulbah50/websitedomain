# Legacy Beauty Academy - Professional Makeup Business Website

A complete, professional frontend website for **Legacy Beauty Academy**, a makeup training academy and beauty services business founded by Elizabeth Tengbeh.

## Features

- **Luxury Black & Gold Design** matching the official LBA branding
- **Student Registration & Login** with client-side security (password strength, input sanitization, session tokens)
- **Products Catalog** with prices for makeup kits and tools
- **Services Menu** (Bridal, Editorial, Natural, Glam, Traditional African, Creative/Halloween)
- **Gallery** with academy showcase photos + student photo upload system
- **Activities Log** for uploaded work
- **Contact Page** with location and phone
- **Responsive** design for mobile and desktop
- **Security Features**:
  - Input sanitization against XSS
  - Strong password requirements
  - Session tokens with 24-hour expiry
  - File type & size validation on uploads
  - Client-side storage (localStorage) for demo purposes

## How to Use

1. Open `index.html` in any modern web browser
2. Navigate through pages using the menu
3. Register a student account to unlock photo uploads
4. Browse products and services
5. Upload makeup photos from the Gallery page (after login)

## File Structure

```
legacy-beauty-academy/
├── index.html
├── about.html
├── services.html
├── products.html
├── gallery.html
├── register.html
├── login.html
├── contact.html
├── css/styles.css
├── js/script.js
├── images/          (logo + professional photos)
└── README.md
```

## Notes

- This is a pure HTML/CSS/JavaScript frontend website (no server required).
- User data and uploads are stored in the browser's localStorage for demonstration.
- For production deployment, connect to a real backend, use HTTPS, and implement proper server-side authentication and file storage.

## Branding

- **Name**: Legacy Beauty Academy (LBA)
- **Founder**: Elizabeth Tengbeh
- **Contact**: 0770220135
- **Location**: Barnesville Band and Stop
- **Theme**: Elegant black background with gold accents

© 2025 Legacy Beauty Academy
