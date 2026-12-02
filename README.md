# Espresso Yourself — React Storefront

A coffee and food ordering interface connected to a separate Express REST API.

[Backend and EJS admin](https://github.com/ulugbek-lab/espresso-yourself) · [Developer portfolio](https://chris-portfolio-iota.vercel.app)

## Features and stack

- Product catalog, search, filtering and detail screens.
- Shopping basket, order history, login, signup and member profile.
- React 18, TypeScript, Material UI, React Router and Axios.
- Redux Toolkit for screen state, Context API for session-related state, reusable components and custom hooks.

## Architecture

```mermaid
flowchart LR
  UI["Screens and components"] --> State["Redux / Context / hooks"]
  UI --> Services["Axios services"]
  Services --> API["Express REST API"]
  API --> DB[("MongoDB")]
  API --> Cache[("Redis")]
```

## Local setup

Start the [backend](https://github.com/ulugbek-lab/espresso-yourself) first.

```bash
git clone https://github.com/ulugbek-lab/espresso-yourself-frontend.git
cd espresso-yourself-frontend
yarn install --frozen-lockfile
```

Create a local `.env.local`:

```dotenv
REACT_APP_API_URL=http://localhost:3055
```

```bash
yarn start
```

Open http://localhost:3066.

## Source guide

- [App routes and layout](src/app/App.tsx)
- [Redux store](src/app/store.ts)
- [Authentication context](src/app/context/ContextProvider.tsx)
- [REST services](src/app/services)

## Build and verification

```bash
yarn build
yarn test --watchAll=false
```

Build and test results have not been independently verified. The storefront requires its backend for live catalog and order functionality.
