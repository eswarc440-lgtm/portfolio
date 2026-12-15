# Sattva — Carbon Footprint & Sustainability Analytics

Sattva is an AI-assisted carbon-footprint monitoring and sustainability analytics project concept for individuals and organisations.

The project metadata describes a platform intended to help users understand emissions and explore ways to reduce their environmental impact. Verify each feature in the current source before treating it as implemented.

## Technology

- React 19
- JavaScript / TypeScript project tooling
- Vite
- Express
- Firebase
- Google GenAI SDK
- Leaflet
- Recharts
- Motion
- Tailwind CSS

## Run locally

Prerequisites: Node.js and npm.

~~~bash
npm install
npm run dev
~~~

Review package.json and .env.example for the exact server and development commands and required environment variables.

## Environment and security

- Configure only the variables required by the current source.
- Keep Gemini API keys and Firebase credentials out of browser code.
- Never commit .env files, service-account keys or private credentials.
- Review Firestore rules before deployment.

## Available scripts

| Command | Purpose |
|---|---|
| npm run dev | Start the development server |
| npm run build | Build the frontend and server bundle |
| npm run start | Start the built server |
| npm run lint | Run TypeScript checks |
| npm run clean | Remove generated build output |

## Sustainability data integrity

Emissions estimates depend on the quality, scope and provenance of activity data and emission factors. Document calculation boundaries, source datasets, units, assumptions and uncertainty. AI-generated recommendations should be clearly separated from measured or calculated emissions.

## Project status

An evolving sustainability analytics project. Publish performance or impact claims only when supported by transparent calculations and reproducible evidence.
