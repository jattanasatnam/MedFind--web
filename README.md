# MedFind — Clinic, Pharmacy & Hospital Locator

MedFind is a full-stack medical care navigation web application that helps users locate nearby clinics, pharmacies, medical stores, and hospitals, prioritize open and highly rated facilities in real time, check clinic/pharmacy webpages and Google web data for medication availability, and compare hospitals based on patient reviews and proximity.

## Key Features

- **Interactive Facility Map:** Powered by Google Maps Platform (`@vis.gl/react-google-maps`) with category-coded Advanced Markers (`Clinics`, `Pharmacies`, `Hospitals`), Place Autocomplete search, radius filtering (3–20 km), real-time open/closed schedule status, and driving/walking route overlays via the Routes API.
- **AI Availability Prioritization:** Server-side Gemini analysis evaluates nearby facilities by real-time open status, verified rating volume, and distance to highlight immediately available care.
- **Medicine & Pharmacy Webpage Checker:** Discovers nearby pharmacies and medical stores via Places API (New), inspects clinic/pharmacy webpages, and queries Google Search grounding to check medication availability, prescription guidance, phone numbers, and directions.
- **Hospital Review & Proximity Ranking:** Ranks nearby hospitals by weighted patient ratings, review volume, and distance, with AI-generated summaries of patient review feedback.
- **Saved Care Directory:** Bookmark frequently visited clinics, pharmacies, or hospitals locally for one-click route and contact access.

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS v4, Lucide Icons, `@vis.gl/react-google-maps`
- **Backend:** Node.js, Express, TypeScript (`tsx`)
- **APIs & AI:** Server-side `@google/genai` (Gemini API with Google Search grounding), Google Maps JavaScript API, Places API (New), Routes API

## Environment Variables

Create a `.env` file based on `.env.example`:

- `GEMINI_API_KEY` — Server-side Gemini API key (never exposed to the client)
- `VITE_GOOGLE_MAPS_API_KEY` / `GOOGLE_MAPS_API_KEY` — Google Maps Platform API key
- `APP_URL` — Hosted application URL

## Getting Started

```bash
npm install
npm run dev
