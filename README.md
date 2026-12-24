# usora

A private web app for couples: count your days together, keep memories as polaroids, find date spots and plan things together.

## Features

- **Home:** day counter, photo missions and upcoming special dates
- **Discover:** search for cafés, date spots and other places
- **Memories:** polaroids and your world map
- **Together:** mood, check-ins and date ideas
- **Google sign-in:** your space is saved to your account and opens on any device
- **Partner sync:** share with one partner through Firebase

## Project structure

```
public/
  index.html             the whole app
  sw.js                  offline cache
  manifest.webmanifest   install settings
  icon-*.png             app icons
firebase.json            hosting settings
firestore.rules          database security rules
```

## Setup

1. Create a project at https://console.firebase.google.com.
2. In **Authentication > Sign-in method**, enable **Google** and choose a support email.
3. Create a **Firestore Database** in production mode.
4. In **Project settings > Your apps**, add a Web app and copy its config.
5. In `public/index.html`, find `PASTE YOUR FIREBASE CONFIG HERE` and replace `null` with your config.

## Deploy

Install Node.js (LTS), then run these in the folder that contains `firebase.json`:

```
npm install -g firebase-tools
firebase login
firebase use --add
firebase deploy --only hosting,firestore:rules
```

The last command prints your Hosting URL.

## Updating

Edit the files, then deploy again. If you change the app, raise the cache version in `public/sw.js` (for example `usora-v18` to `usora-v19`).

## Privacy

Shared data can only be read by the two accounts that are members, as set in `firestore.rules`. Send your invite link only to your partner, because anyone with it can take the second spot while it is empty. Photos are shrunk in the online copy, so keep your originals.
