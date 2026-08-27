# Arcade Duo

A tiny peer-to-peer 2-player arcade (Tetris VS + Rock Paper Scissors), plus a solo Tetris practice mode. Built with vanilla JS, HTML5 Canvas, and [PeerJS](https://peerjs.com/) (WebRTC) for direct browser-to-browser play — no backend required.

## Design
A light, breezy, pastel look throughout — landing page *and* gameplay screens (no dark mode anywhere by design). Tetromino pieces drift down as ambient background motion on the landing page; the PLAY button is itself a soft, oversized O-piece. Tapping it opens a bottom sheet with three ways in: **Play solo**, **Create a room**, **Join a room**.

People can personalize it themselves via the 🎨 icon: five pastel color themes (Sky / Peach / Lilac / Mint / Blossom), plus a sound on/off toggle and a volume slider. Preferences are saved in the browser (`localStorage`) so they persist between visits.

## Play
- **Multiplayer**: Tap Play → "Create room" and share the 5-character code (or link). The other player taps Play → "Join a room" and enters it. Once connected, either player can start Tetris VS or RPS from the lobby.
- **Solo**: Tap Play → "Start solo" — no room or second player needed.

### Rumble Stack (Tetris VS only, 2 players)
At random, unpredictable moments during Tetris VS, both boards pause and a quick Rock-Paper-Scissors duel — Rumble Stack — pops up (3-2-1 countdown, ~2.5s to choose, sudden death on a tie). The winner then has ~9 seconds to tap out any 5 pieces (repeats allowed, no limit) and choose where they land: **boost their own next 5 pieces**, or **sabotage the opponent's next 5**. If they don't choose in time, it auto-fills randomly and picks a side at random. Only the host device schedules rumbles (to avoid both peers triggering one at once); the mechanic is skipped entirely in solo play.

## Requirements
- Must be served over **HTTPS** (or `localhost`) — WebRTC/PeerJS and clipboard APIs require a secure context. This is handled automatically by GitHub Pages, Vercel, and Netlify.
- No build step, no dependencies to install — it's a single static `index.html`.

## Local preview
```
npx serve .
# or
python3 -m http.server 8080
```

## Deploy

### Netlify
1. Push this folder to a GitHub repo (see below).
2. [app.netlify.com](https://app.netlify.com) → "Add new site" → "Import an existing project" → pick the repo.
3. Build command: *(none)*. Publish directory: `/` (repo root).
4. Deploy.

### Vercel
1. Push this folder to a GitHub repo (see below).
2. [vercel.com/new](https://vercel.com/new) → import the repo.
3. Framework preset: "Other" / static. No build command needed.
4. Deploy.

## Push to GitHub
```
git init
git add .
git commit -m "Arcade Duo: Tetris VS + RPS + solo Tetris"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

## Notes / known limitations
- Uses a Metered.ca free-tier TURN server (`standard.relay.metered.ca`, 20GB/month) alongside public STUN, so connections should hold up across most NATs and corporate firewalls. The TURN username/credential are embedded in the client code — normal for a backend-less static site, but not a secret; the free-tier cap is the only real limit if traffic ever spikes.
- PeerJS is loaded from the unpkg CDN without a Subresource Integrity (SRI) hash. Fine for a personal prototype; consider pinning a specific version with an SRI hash (or self-hosting the library) before wider distribution.
- Room codes are short (5 chars) and unauthenticated — anyone with the code can join. Acceptable for casual play with friends; not suitable if you need private/invite-only rooms.
