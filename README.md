# 🎄 Family Chrisma — WhatsApp Secret Gift Game

A free, single-page, zero-backend Secret Santa ("Chrisma") web app designed for families and groups, shared directly over **WhatsApp** via **GitHub Pages**.

## ✨ Features
- **Flexible Group Size (Default 10, Unlimited):** Starts with 10 member slots and lets you add as many members as you need (`+ Add Member`, `+5`, or **Paste List**).
- **Single-Page Christmas UI:** Twinkling holiday lights, gentle animated snowfall, confetti reveal, quick budget chips, and light/dark theme support.
- **Random Draw with Exclusions:** Cryptographically random assignment (`crypto.getRandomValues`) with optional "Cannot Draw" rules (such as couples or parents/kids).
- **Link-Only Private Reveal:** Each member gets a unique `#code=...` WhatsApp link that opens straight to a distraction-free **Tap the Gift Box 🎁** reveal screen. There is no manual code decoder.
- **Organizer Browser Guard:** Locks the organizer's browser to either **Organize Only** (blocks all player links) or **I Am Playing Too** (allows opening only your own match while blocking all other players' links).
- **Zero Server / Zero Database:** No names or matches are ever stored on any server—all draws run locally in the browser.

## 🚀 How to Host Free on GitHub Pages
1. Create a **Public** repository on GitHub (for example, `family-chrisma`).
2. Upload `index.html` and `.nojekyll` from this folder.
3. Go to **Settings → Pages**, set **Source** to **Deploy from a branch**, pick `main` and `/ (root)`, and click **Save**.
4. Open your live link at `https://<your-username>.github.io/<repo>/`.

## 🎁 How to Play
1. **Setup:** Enter the event title, optional budget/date, choose your **Organizer Browser Guard** setting, and add your family members (with optional gift hints and exclusion rules).
2. **Draw & Share on WhatsApp:** Click **🎄 Draw Secret Chrisma Matches**, post the group rules message, and tap **📲 WhatsApp** (or **📋 Copy Link**) for each member.
3. **Unwrap:** Each member taps their private WhatsApp link on their own phone to unwrap who they are gifting!
