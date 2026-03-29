# Traveller Agent

Traveller Agent is a modern Next.js travel-planning MVP for building personalized trips when the traveler has no local knowledge.

## What this starter includes

- Destination and traveler profile form
- Day-by-day itinerary from day 1 to the last day
- Support for vegetarian, non-vegetarian, and vegan food planning
- Hotel recommendation cards
- Taxi and movement planning suggestions
- Live trip tracker preview for current checkpoint and next move
- Responsive dark UI built with Next.js, TypeScript, and Tailwind CSS

## Tech stack

- Next.js App Router
- TypeScript
- Tailwind CSS
- ESLint

## Getting started

1. Install dependencies:
   - `npm install`
2. Start the development server:
   - `npm run dev`
3. Open `http://localhost:3000`

## MVP scope

This version uses smart local generation logic in the client to shape itineraries and recommendations. It is ready to be extended with:

- live map and geolocation providers
- booking APIs for hotels and taxis
- restaurant and place discovery APIs
- authentication and saved trips
- real-time trip tracking and notifications

## Backend travel APIs

The app now includes backend route handlers under `src/app/api/travel`:

- `GET /api/travel/route`
   - Returns destination center + route checkpoints for the active trip day.
   - Query params: `destination`, `days`, `pace`, `budget`.
- `GET /api/travel/nearby`
   - Returns nearby `hotels`, `restaurants`, and `taxis`.
   - Query params: `destination`, `budget`.
- `GET /api/travel/live`
   - Returns live tracker snapshot (`currentSpot`, `nextMove`, `activeIndex`).
   - Query params: `destination`, `tick`.
   - Supports SSE mode with `stream=1` for real-time events.

### Data providers and fallback behavior

- By default, these APIs work with deterministic fallback data (no keys required).
- If `GEOAPIFY_API_KEY` is set, the APIs use Geoapify geocoding + nearby places where available.
- If provider calls fail, responses automatically fall back to local generated data.

## Environment setup

1. Copy `.env.example` to `.env.local`.
2. Optionally set:
    - `GEOAPIFY_API_KEY=<your-key>`

Without the key, the app still runs fully using fallback route and nearby data.

## Project structure

- `src/app` - app shell and UI
- `src/app/api/travel` - backend travel APIs (route, nearby, live)
- `src/lib/trip-planner.ts` - trip generation logic and sample data

## Next recommended upgrades

- connect Google Maps or Mapbox for route tracking
- connect hotel and activity APIs
- store itineraries in a database
- add user accounts and trip sharing
