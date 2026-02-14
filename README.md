# Crime.app

**Calm, transparent, data-first crime + safety intelligence.**

## Vision

Help people make informed decisions without panic.

## Products

### Mobile App
Personalized tracking + alerts for areas you care about (home, work, travel, family):
- Clean map interface
- Credible sourcing
- High-signal notifications
- Personalized area tracking

### Web (SEO)
Programmatic pages ranking for:
- `{city} crime rate`
- `{zip} crime`
- `{city} car break-ins`
- etc.

Features:
- Visually appealing dashboards
- Clear methodology
- Source transparency

## Trust Differentiator

Everything shows:
- **Source** — where the data comes from
- **Freshness** — when it was last updated
- **Coverage** — what's included/excluded
- **Limitations** — what the data can't tell you

No fear-mongering. Just facts.

## Tech Stack

- **Mobile**: React Native (Expo)
- **Web**: Next.js (for SEO)
- **Backend**: Supabase
- **Maps**: Mapbox or similar

## Project Structure

```
crime-app/
├── app/           # Expo Router screens
├── components/    # Shared UI components
├── lib/           # Business logic, stores, utils
├── __tests__/     # Jest tests
├── web/           # Next.js SEO site (TBD)
└── assets/        # Images, fonts
```

## Getting Started

```bash
npm install
npx expo start --tunnel
```
