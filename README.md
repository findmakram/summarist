# Summarist

A book-summary web app: browse curated titles, read summaries, listen with a built-in audio player, keep a personal library, and subscribe through Stripe. Built with Next.js, TypeScript, Firebase and Redux Toolkit.

**Live demo:** https://summarist-seven.vercel.app

![Screenshot of Summarist](./Summarist.png)

## Features

- Sign in with email and password, Google, or a guest account. Password reset via Firebase Auth.
- "For You" page with selected, recommended and suggested books
- Book detail pages and an audio player with play, pause, skip and seek
- Personal library of saved and finished books
- Debounced search by title or author
- Monthly and yearly plans paid through Stripe Checkout (Firebase Stripe extension)
- Skeleton loaders while content loads

## Tech stack

| Area | Tools |
| --- | --- |
| Framework | Next.js (App Router), React, TypeScript |
| Styling | Tailwind CSS, MUI |
| State | Redux Toolkit |
| Auth and data | Firebase Auth, Firestore |
| Payments | Stripe via the Firebase "Run Payments with Stripe" extension |
| Book data | REST API on Cloud Functions (`getBooks`, `getBook`, `getBooksByAuthorOrTitle`) |
| Hosting | Vercel |

## Getting started

Requires Node.js 20.19+ (22 LTS recommended) and a Firebase project.

```bash
git clone https://github.com/findmakram/summarist.git
cd summarist
npm install
touch .env.local             # then add the variables below
npm run dev                  # http://localhost:3000
```

### Environment variables

Set these in `.env.local` (and in your Vercel project). They come from the Firebase console under **Project settings → Your apps**.

| Variable | Description |
| --- | --- |
| `NEXT_PUBLIC_FIREBASE_API_KEY` | Firebase web API key |
| `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN` | Auth domain |
| `NEXT_PUBLIC_FIREBASE_PROJECT_ID` | Project ID |
| `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET` | Storage bucket |
| `NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID` | Messaging sender ID |
| `NEXT_PUBLIC_FIREBASE_APP_ID` | App ID |

`NEXT_PUBLIC_` values ship to the browser. Firebase web config is meant to be public, so protect data with Firestore security rules. In particular, only the signed-in user should be able to write `customers/{uid}/checkout_sessions`.

## Scripts

| Script | Description |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` | Production build |
| `npm start` | Serve the production build |
| `npm run lint` | Run ESLint |

## Project structure

```
src/app/(pages)/    for-you, book, player, library, settings
src/app/choose-plan Subscription plans and Stripe checkout
src/app/components/ Shared UI (sidebar, search, modals, skeletons)
src/firebase/       Firebase init and Stripe checkout helpers
src/redux/          Store plus auth and user slices
```

## Author

Makram Ibrahim: [findmak.com](https://www.findmak.com) · [GitHub](https://github.com/findmakram) · [LinkedIn](https://www.linkedin.com/in/mak-ibrahim/)
