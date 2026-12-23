# বাজার দর (BazarDor)

**Daily market prices for Bangladesh, in Bangla.** See today's price of rice, lentils, oil, vegetables, fish and more, spot what went up or down, and compare prices between markets.

> চাল, ডাল, তেল, সবজি, মাছ, মাংসসহ নিত্যপণ্যের আজকের দর এক নজরে।

| | |
|---|---|
| Live site | https://ph-assn-7-bazar-dor.vercel.app |
| Built for | Programming Hero, Batch 14, Assignment 7 |

![BazarDor home page](docs/screenshots/home.webp)

**Contents:** [How it works](#how-it-works) · [Features](#features) · [Screens](#screens) · [Architecture](#architecture) · [Tech stack](#tech-stack) · [Run it locally](#run-it-locally) · [Project structure](#project-structure)

## How it works

```mermaid
flowchart LR
  H[Home<br/>ticker, risers, fallers] --> C[Category<br/>sort by price]
  H --> P{Signed in?}
  C --> P
  P -- yes --> D[Product details<br/>price per market]
  P -- no --> S[Sign in] --> D
```

## Features

| বাংলা | What it does |
|---|---|
| **লাইভ প্রাইস টিকার** | A moving strip under the menu shows prices and the daily change (▲ ▼) |
| **আজ দাম বেড়েছে / কমেছে** | The biggest risers and fallers of the day |
| **ক্যাটাগরি** | Eight categories with low-to-high and high-to-low sorting that reads Bangla digits (`১৪৮`) as real numbers |
| **বাজারভিত্তিক তুলনা** | Highest, lowest and average price, plus a table for each market. Members only |
| **অ্যাকাউন্ট** | Email and password, Google or GitHub, with a page to update your name and picture |

Skeleton loaders, empty states, toasts and a custom 404 page are included.

## Screens

| Category page | Sign in |
|---|---|
| ![Rice category with price cards](docs/screenshots/category.webp) | ![Sign-in page in Bangla](docs/screenshots/sign-in.webp) |

## Architecture

```mermaid
flowchart LR
  B[Browser] --> N[Next.js app]
  N --> L[Data layer<br/>60-second cache]
  L -- first try --> A1[BazarDor API]
  L -- if it fails --> A2[Backup API]
  N --> BA[Better Auth] <--> D[(MongoDB)]
  BA --> G[Google and GitHub]
```

- **Two price sources:** if the first API fails, the app asks the second one.
- **Fresh but fast:** prices are cached for 60 seconds.
- **Always a menu:** if both APIs fail, the category list still shows from a built-in copy.

## Tech stack

Next.js 16, TypeScript, Tailwind CSS 4, Better Auth, MongoDB, React Hot Toast, Lucide, and the Hind Siliguri font for Bangla text.

## Run it locally

```bash
git clone https://github.com/TanimSec/PH-ASSN7-BazarDor.git
cd PH-ASSN7-BazarDor
npm install
cp .env.example .env.local   # fill in the values
npm run dev                  # http://localhost:3000
```

| Variable | Purpose |
|---|---|
| `MONGODB_URI` | Database for accounts |
| `BETTER_AUTH_SECRET` | Signs sessions. Required: use your own long random value |
| `BETTER_AUTH_URL`, `NEXT_PUBLIC_APP_URL` | Public URL of the app |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Optional Google sign-in |
| `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET` | Optional GitHub sign-in |

## Project structure

```text
src/
  app/
    category/[slug]/   sorted product list
    product/[slug]/    members-only price comparison
    profile/           account and update form
    signin/  signup/   authentication pages
  components/          navbar with ticker, hero, product card, footer
  lib/                 price APIs, auth, Bangla number and date helpers
```

## Contact

Made by **Tasnim Rahman Tanim** · [GitHub](https://github.com/TanimSec) · [LinkedIn](https://www.linkedin.com/in/contacttasnimrahmantanim)
