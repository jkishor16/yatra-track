# YatraTrack

A mobile-friendly, installable Progressive Web App (PWA) for the family's Thane–Ujjain–Omkareshwar–Indore–Chhatrapati Sambhajinagar–Shegaon road trip (26 Dec 2026–2 Jan 2027).

## First version
- Day-wise itinerary and route link
- Temple/aarti booking status and reference notes
- Expense tracker with ₹75,000 budget
- Odometer log and permission-based GPS location
- Packing and child-safety checklist
- Emergency contacts
- Local browser storage and basic offline caching

## Run locally
Open `index.html` in a browser for basic use. For PWA installation and service worker support, serve the folder over HTTPS or localhost.

## Deploy
GitHub Pages can host this static app: repository Settings → Pages → Deploy from a branch → main → /(root). It will remain a private repository, but **GitHub Pages access/privacy depends on your GitHub plan and Pages settings**; do not publish private family information or sensitive medical data in the static source.

## Data and privacy
Trip entries are currently saved in localStorage on the current browser/device. They do not sync between family phones and can be lost if browser data is cleared. Do not enter passwords, payment card details, or sensitive medical records. Add authenticated cloud sync (for example Supabase with row-level security) before multi-device sharing.

## Next milestones
1. Supabase authentication and encrypted/controlled family sharing
2. Route distance and map integration
3. Backup/export and import
4. Capacitor Android wrapper and Play Store preparation

This is a trip organizer, not a live booking provider. Verify temple schedules, hotel reservations, road conditions and emergency contacts with official sources.