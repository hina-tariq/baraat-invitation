# Barat Invitation (red and cream theme): Dr. Maira Tahir & Dr. Zaigham Amjad

A single-page digital invitation (plain HTML, CSS and JavaScript, no build step).

## Files
- `index.html`: the whole invitation (design, text, QR image and scripts)
- `vercel.json`: Vercel settings
- `README.md`: this file

## Deploy on Vercel
1. Unzip this folder.
2. Go to https://vercel.com/new and upload the folder, or run `npx vercel --prod` inside it.
Framework preset: **Other**. Build command: none. Output directory: leave empty.

## Editing the invitation
Open `index.html` and find the `CONFIG` block at the start of the `<script>` section.

| What | Field |
|---|---|
| Bismillah text | `bismillah` |
| Parents | `hosts` (currently "Begum & Brig Rehman Tahir SI(M)") |
| Bride / groom | `bride`, `groom` |
| Groom's parents | `groomParents` |
| Date and day | `date` |
| Guest arrival / dinner | `arrival`, `dinner` |
| Venue name and location | `venue` |
| Google Maps link | `mapsLink` |
| QR image | `qrImage` |
| Looking Forward names | `lookingForward.names` |
| RSVP numbers | `rsvp.numbers` (tap-to-call links) |
| Colours | `colors` |

Notes on the card text:
- The printed card spells the day "THRUSDAY"; the page shows "Thursday" (17 December 2026 is a Thursday).
- The venue is kept as printed: "Garrision Officers' Mess". Edit `venue.name` to correct the spelling.

## Fonts
Headings and names use Playfair Display italic (Google Fonts). To change it, edit `--font-script` and the Google Fonts link at the top of `index.html`.

## Music
The song plays through YouTube's official player (nothing is downloaded or copied).
- `music.youtubeId`: the video ID (currently `WSga6tWH9lo`)
- `music.youtubeUrl`: link shown if the player is blocked
- `music.audioSrc`: optional. Put your own `.mp3` URL to play that instead of YouTube.

The song starts automatically when the guest taps "Open Invitation" (the player is prepared while the cover is showing). If a phone blocks it, the next touch on the page or the "Music On" button starts it.
