<p align="center">
  <img src="docs/screenshots/home.jpg" alt="Ecomorph Projects homepage" width="100%" />
</p>

# Ecomorph Projects Ltd: Corporate Website

A corporate website for **Ecomorph Projects Ltd**, a Nigerian company providing logistics and procurement, civil/construction works, and oil and gas services. It presents their services, eco-friendly modular construction and project portfolio for clients such as Chevron, Mobil and Pioneer Natural Resources. It also captures leads through a contact form.

**Live:** [ecomorphprojectsltd.com](https://www.ecomorphprojectsltd.com)

## Overview

Client project delivered through [9stack](https://github.com/prosper20/9stack). Ecomorph needed a professional online presence to win business from oil and gas operators and other corporate clients. The site had to show field projects with plenty of images, explain their sustainable modular building method, and route enquiries straight to the team's inbox.

## Features

- **Hero slider** covering the four business lines: logistics and procurement, civil engineering, construction, and oil and gas.
- **Our Work** portfolio: project cards with photo galleries, client name, location and scope of each engagement.
- **Eco-friendly construction** page: the prefabricated/modular build process and a project showcase.
- **Contact form with email delivery**: a Next.js Route Handler (`/api/contact`) sends submissions via [Resend](https://resend.com). The sender and recipient are configured through environment variables.
- Animated company statistics (react-countup) on the About page, an embedded office map, and blog and privacy pages.
- SEO and social metadata (Open Graph/Twitter), plus a responsive, mobile-first layout.

## Tech stack

| Layer | Tools |
|---|---|
| Framework | Next.js 15 (App Router), React 19, TypeScript |
| Styling and motion | Tailwind CSS 4, Framer Motion, react-countup |
| Email | Resend (Next.js Route Handler) |
| Hosting | Vercel |

## Screenshots

| Services and about | Project portfolio |
|---|---|
| ![Services](docs/screenshots/services.jpg) | ![Projects](docs/screenshots/projects.jpg) |
| **Eco-friendly construction** | **Contact form** |
| ![Eco-friendly](docs/screenshots/eco-friendly.jpg) | ![Contact](docs/screenshots/contact.jpg) |

<p align="center"><img src="docs/screenshots/mobile.jpg" alt="Mobile view" width="260" /></p>

## Getting started

```bash
git clone https://github.com/prosper20/ecomorph.git
cd ecomorph
npm install
npm run dev      # http://localhost:3000
```

To get contact-form emails working locally, create `.env.local`:

```bash
RESEND_API_KEY=your_resend_key
FROM_EMAIL=you@yourdomain.com   # optional
TO_EMAIL=inbox@yourdomain.com   # optional
```

Other scripts: `npm run build`, `npm run start`, `npm run lint`.

## Author

**Bobson Prosper Paebi** ([@prosper20](https://github.com/prosper20)), lead developer through 9stack: design implementation, the Next.js build, the contact/email integration and deployment. Portfolio: [bubstack-dev.vercel.app](https://bubstack-dev.vercel.app)
