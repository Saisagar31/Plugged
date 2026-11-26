# Plugged

Plugged is a frontend-only campus event and club directory for Ramaiah Institute of Technology, Bengaluru. The demo opens as Sai Sagar with 12 events, six clubs and eight switchable profiles. All changes live in the current browser.

## Run locally

Use Node.js 22.12+ or Node.js 24 and npm.

```sh
npm ci
npm run dev
```

Open the local address printed by Vite. No credentials or environment file are required.

## Production and offline use

```sh
npm run build
npm run preview
```

The build runs strict TypeScript checks, bundles the application in `dist/` and generates a service worker with a versioned asset cache. Open the production site once while connected to load the cache. After installation, direct event links and refreshes work offline. Service workers require HTTPS or localhost. Development mode uses Vite's live reload.

For Vercel or Netlify, use `npm run build` as the build command and `dist` as the output directory. The repository includes SPA fallback rules for both hosts.

## Try the demo

- **Discover** ranks events using follows, interests, mutuals and timing. Combine search, filters and vibe chips, or switch to Following and Saved.
- **Pulse** lists live and starting-soon events. Open an event to RSVP, invite friends, comment, share a poster or download a calendar entry.
- **Clubs** lets you follow campus groups and browse their upcoming and past events.
- **Calendar** shows Going and Maybe events in week and month views. Accept overlapping events to see clash controls.
- **Organizer** supports fixed dates and polls, ticket tiers and promo codes, waitlists, guest approval, co-hosts, check-in and CSV export.
- **Profile** shows shared attendance, interests, saved events and entry passes.
- **Demo controls** switches the active user and role. Select Reset demo data and confirm to restore the seed.

The [60-second demo script](DEMO_SCRIPT.md) identifies the seeded scenarios and routes.

## Local data

React Context and a reducer store changes under `plugged_hackathon_v1` in localStorage. Seeded schedules move forward when the app reopens more than three hours after its seed anchor. Edited schedules and newly created events retain the dates you choose. The app resizes uploaded images before storing them. If the browser rejects a write, the current session continues in memory and shows a storage message.

Invitations, blasts and approvals appear in the recipient's demo inbox in the same browser. Payment confirmation is simulated. The visual entry pass includes a code that the host can paste into Simulate QR scan. Google Calendar and configured payment links open their external destinations only when selected.

## Design

The supplied Partiful design file guides the monochrome canvas, alternating section surfaces, sharp cards and buttons, pale pill navigation and uppercase display type. The app bundles Inter Tight and Inter as substitutes for the proprietary display and body fonts. Posters, club marks and avatars are local artwork. Dark is the initial theme. The theme switch exposes the light palette.

See [STYLE_HOOKS.md](STYLE_HOOKS.md) for component selectors.

## Landing chat animation

The Discover hero plays a 13.8-second campus conversation that includes the Overnight Mini-Hackathon invite. It pauses when less than 40% of the stage is visible or the tab is hidden. Reduced motion displays the finished conversation. Screen readers receive one summary.

The illustrated chat uses 20px bubbles and a 24px stage to resemble a messaging app. Bubble entrances, typing dots and the looping fade are confined to this illustration. The default backdrop uses local geometric shapes. To use a campus photo, add `public/assets/landing/hero-photo.jpg` and rebuild.

## Mega menu

On desktop screens at least 1024px wide with a fine hover pointer, hover or focus a navigation link to preview campus activity. The six panels use the current demo user's events, clubs, RSVPs and mutuals. Discover shortcuts open the feed with the selected tab, category, vibe or time window.

Use Left/Right or Home/End to move between destinations. Down enters the open panel, Tab follows its links, and Escape closes it and returns focus to its trigger. The menu extends the pill navigation with a rounded panel and feature card. A dimmed, blurred backdrop separates it from the page. Reduced motion makes panel changes immediate.
