# Travelume

> Travel guides for anywhere on Earth.

Travelume is a Next.js travel companion that lets you explore cities, regions, and countries. It features an interactive globe, detailed bento grids for local sights and cuisines, and dynamic metadata attributions.

## Previews

### Homepage (with spinning interactive globe)
![Travelume Homepage Preview](public/homepage_screenshot.png)

### Travel Guide (with dynamic editorial layout and bento grids)
![Travelume Guide Preview](public/guide_screenshot.png)

---

## Features

- **Interactive 2D Globe**: Features rotation via scroll-wheel navigation, custom glow-effect coordinates, and detailed city tooltip cards.
- **Dynamic Bento Grids**: Highlights curated **Places to go**, **Food to try**, **Outdoor activities**, and **Local markets**.
- **Responsive Layout**: Designed with a warm editorial paper theme, featuring smooth animations (Framer Motion) and full responsiveness.
- **AI-Powered Travel Assistance**: Generates tailored travel plans, local recommendations, and details utilizing DeepSeek's fast chat engine (`deepseek-chat`).
- **Dynamic Photo Attribution**: Clean attribution modules fetching images from **Wikimedia Commons** and **Pexels**, displaying proper licenses and photographer links.
- **Edge-Ready Architecture**: Configured with unoptimized image loader support, tailored for serverless edge deployments on **Cloudflare Pages**.

---

## Tech Stack

- **Framework**: Next.js (Pages Router)
- **Styling**: TailwindCSS, CSS Modules
- **Animations**: Framer Motion
- **Database / API**: Supabase, Pexels API, Wikimedia Commons API
- **AI Integration**: DeepSeek Chat API

---

## Getting Started

### 1. Prerequisites
Create a `.env` file in the root directory and add the following keys:
```env
NEXT_PUBLIC_API_KEY=your_app_api_key
NEXT_PUBLIC_PEXELS_API_KEY=your_pexels_key
DEEPSEEK_API_KEY=your_deepseek_key
```

### 2. Run the Development Server
Install dependencies and run the local server:
```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to see the result.

