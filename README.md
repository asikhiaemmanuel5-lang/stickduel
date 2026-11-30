# Stick Duel

A hand-drawn stickman sword game site plus a 1v1 PvP arena with online play.

```
index.html          STICKVERSE, the animated 2D home page (this is what / shows)
duel/index.html     Stick Duel website (survival game, high scores, about, arsenal)
arena/index.html    the PvP arena (vs CPU, 2 players, online with a code)
vercel.json         tells Vercel to serve clean URLs
```

No build step and no dependencies to install. It is plain HTML, CSS and JavaScript.

## Run it locally (VS Code)
1. Open this folder in VS Code (File > Open Folder).
2. Install the "Live Server" extension, then right-click `index.html` > Open with Live Server.
   (Or run `npx serve .` in the terminal.)

## Deploy to Vercel
**Option A, GitHub (recommended):**
1. Put this folder in a new GitHub repo (`git init`, `git add .`, `git commit -m "first"`, push).
2. Go to vercel.com/new, import the repo.
3. Framework Preset: **Other**. Leave Build Command and Output Directory empty. Click Deploy.

**Option B, CLI:**
1. `npm i -g vercel`
2. Run `vercel` in this folder and answer the prompts, then `vercel --prod`.

Your site will be at `https://your-project.vercel.app` and the games at `/duel` and `/arena`.

## How online play works
The arena uses PeerJS (loaded from a CDN) so two browsers connect directly using the code.
Player 1 taps Create code, Player 2 types it and taps Join.
- It needs internet access to `0.peerjs.com` (PeerJS free broker) the first time.
- Strict networks (some school, office or mobile connections) can block direct connections.
  If that happens for you, you would need to add a TURN server (e.g. from Metered or Twilio) in the `new Peer(...)` calls.

## Known limits
- **High scores** are saved per device (browser storage). A shared online leaderboard needs a small backend
  such as Vercel KV, Upstash Redis or Supabase.
- Online play is peer to peer. The host's browser runs the fight, so a slow host connection slows both players.
