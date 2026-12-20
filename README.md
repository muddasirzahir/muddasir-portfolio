# Muddasir Zahir — Developer Portfolio

A modern, responsive portfolio website for **Muddasir Zahir**, a MERN stack developer. Built with Next.js, React, Tailwind CSS, and deployed-ready out of the box.

## Features

- Hero section with animated code card
- About, Experience, Skills, Projects, Education, and Contact sections
- Blog integration via [dev.to](https://dev.to) API
- Contact form with email (Nodemailer) and Telegram notifications
- Dark futuristic UI with gradients and animations

## Tech Stack

- **Framework:** Next.js (App Router)
- **UI:** React, Tailwind CSS, SCSS
- **Icons/Animation:** react-icons, lottie-react
- **Forms/Email:** axios, nodemailer, react-toastify

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Environment Variables

Copy `.env.example` to `.env.local` and fill in:

| Variable | Description |
|---|---|
| `NEXT_PUBLIC_APP_URL` | Your app URL (e.g. `http://localhost:3000`) |
| `NEXT_PUBLIC_GTM` | Google Tag Manager ID (optional) |
| `EMAIL_ADDRESS` | Email that receives contact messages |
| `GMAIL_PASSKEY` | Gmail app password for Nodemailer |
| `TELEGRAM_BOT_TOKEN` | Telegram bot token for notifications |
| `TELEGRAM_CHAT_ID` | Telegram chat ID for notifications |

## Customization

All personal content lives in `utils/data/`:

- `personal-data.js` — name, bio, email, social links, resume URL
- `contactsData.js` — contact/social links
- `skills.js` — skills marquee
- `experience.js` / `educations.js` — timeline data
- `projects-data.js` — project cards

Replace `public/profile.png` with a photo of Muddasir Zahir.

## Credits

