# WILDLANDS Firebase Multiplayer Setup

This build restores the original shared-world adapter and reconnects it to Firebase Realtime Database.
The game remains playable locally while Firebase loads or when a network/authentication error occurs.

## Firebase project
- Project ID: `fpsgpt-e25d9`
- Realtime Database: `https://fpsgpt-e25d9-default-rtdb.firebaseio.com`
- Shared lobby path: `wildlandsShared/v1/mainLobby`
- Authentication: anonymous sign-in

## Required Firebase Console settings
1. Open Firebase Console → Authentication → Sign-in method (or Sign-in providers) and enable **Anonymous**.
2. Open Authentication → Settings → Authorized domains and ensure `localhost` is listed.
3. Ensure the Realtime Database exists in the project and uses the database URL above.
4. In Realtime Database → Rules, publish the contents of `database.rules.json`.
   The rules intentionally deny all access by default and permit only authenticated players and the current world-authority client for shared-world writes.

If Firebase CLI is installed, run this from this folder:

```powershell
firebase deploy --only database
```

## Run locally
Run the game over HTTP, not `file://`:

```powershell
py -m http.server 8000
```

Open `http://localhost:8000/world.html`.
Open the same address in a second browser window/profile to test two clients. Both join the same fixed lobby.

## What is synchronized
- Player position, facing, movement/action state, attacks and remote-player rendering.
- Shared actor groups: villagers (including academy students), travellers, traders, wildlife, night enemies, wild enemies, royal units, response knights, crime messengers, war units and horrors.
- Shared world clock, weather, ground items, treasure-chest state, kingdom state and active war.
- Private player profile/inventory and per-player inbox events.
- Hit, player-hit, world-action and chat requests.

One client holds a short-lived authority lease and simulates the shared NPC/enemy world. Other clients interpolate the shared state. If Firebase cannot connect, each client falls back to local simulation rather than freezing.

## Important
- This package does not deploy Firebase rules or change Firebase Console settings automatically.
- The browser's API key is a client configuration value. Never put service-account JSON or private admin credentials in this folder.
- Existing local saves are not cleared by this update.
