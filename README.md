# Glass Hangout v2

A responsive Liquid Glass group hangout with private invite-code rooms, live chat, emoji reactions, online presence, profile pictures, owner/admin controls, and simple room-shared mini-games.

## Backend
GitHub Pages serves only static files. This app uses Firebase Authentication (Anonymous) and Cloud Firestore for realtime chat, room membership, presence, reactions, and game state.

## 1) Create Firebase project
1. Visit https://console.firebase.google.com/ and create a project.
2. Add a Web App and copy its Firebase config.
3. Authentication → Sign-in method → enable **Anonymous**.
4. Firestore Database → Create database.
5. Firestore → Rules: paste `firestore.rules` and Publish.

## 2) Configure the app
Open `app.js`. Replace:
- `PASTE_YOUR_FIREBASE_API_KEY`
- `YOUR_PROJECT_ID`
- `PASTE_YOUR_FIREBASE_APP_ID`

with the matching values from Firebase Project settings → General → Your apps → SDK setup and configuration.

The Firebase web config is expected to be visible in a client-side app. Never put service-account keys or private server credentials in this repository.

## 3) Test locally
Use VS Code Live Server to serve `index.html`. Open two separate browser profiles/windows, enter different nicknames, create a room in one, and join using its six-character code in the other.

## 4) Publish with GitHub Pages
1. Create a GitHub repository (e.g. `glass-hangout`).
2. Upload `index.html`, `app.js`, `firestore.rules`, and this README to the repository root.
3. Repository → Settings → Pages → Deploy from a branch.
4. Select `main` and `/ (root)`, then Save.
5. Share the GitHub Pages URL and room code with friends.

## Features in v2
- Private-by-invite-code rooms (six-character codes; not encryption).
- Live group chat and 😂 ❤️ 🔥 reactions.
- Online friends list using a heartbeat (presence can lag briefly).
- Room owner/admin role controls: owner can promote/demote admins; admins can remove members.
- Profile pictures stored locally in each browser and shared as a small data URL with the room (max 350 KB).
- Shared room mini-games: Tic-Tac-Toe, quick quiz, Truth or Dare prompt deck.

## Limitations and security notes
- This is a fun prototype, not a hardened public chat service. Invite codes are discoverable by anyone you share them with; don't use for sensitive/private information.
- No end-to-end encryption, content moderation, reporting, file uploads, voice/video, or robust anti-spam controls.
- Anonymous Firebase auth is not identity verification. A removed user may potentially rejoin with a fresh browser identity if they get the code again.
- Presence is approximate and expires after roughly 70 seconds without heartbeat updates.
- Profile images are stored in Firestore member documents; keep them small. For production, move image uploads to Firebase Storage with appropriate rules.
- The quiz is a lightweight shared prompt; answers are shown as feedback in the current browser and are not a competitive score system yet.
- Tic-Tac-Toe currently shares the board and turn state; this prototype does not yet enforce one move per assigned player.
- Apply Firestore rules before sharing the site. Review Firebase usage and quotas; configure budget alerts.
