# Changelog

All notable changes to the Endurance wizards.

## 2026-06-11

- **Claude wizard — mode check (fixes a live identity bug):** profile preferences sync to *every* surface, including the desktop app — so the desktop assistant received both the boot trigger and the portable persona, and could announce itself as "portable" while staring at the connected folder. The Step 7 persona now opens with a **MODE CHECK** (try to read the boot file: can → desktop, follow boot; can't → portable), and the end-of-chat handoff is scoped to portable mode only. Step 4 and Step 7 explain why the two triggers coexist safely.
- **Claude wizard — status-check rule (boot template §2):** check-in questions ("what's on deck," "what are we working on") are read-and-report only — never rebuild or regenerate files; flag stale ones in one line. Keeps quick check-ins on smaller models from kicking off file maintenance.
- ChatGPT and monday.com wizards: unchanged this pass (mode-check port pending).

## 2026-06-10

- **Token & memory practices, all guides** (learned from a live vault overhaul):
  - **Lazy boot** — the assistant reads the minimum at greeting (reminders + a digest) and loads everything else on demand; "full boot" on request. Cuts per-session start-up cost roughly in half.
  - **Rolling journal digest** — a small "latest" file (last ~5 days, 2 sentences + open items each) is what the assistant reads at start-up; full month files become archive. On ChatGPT this doubles as the small re-uploaded knowledge file; on monday.com it's a "Latest" Doc or filtered view.
  - **Rules-only operating manual** — history and old diagnoses move to a linked reference note; the boot file/manual stays lean because it loads every session.
  - **Findability & pruning** — `[[wikilink]]` + `Related:` footer habits so notes stay discoverable, and archive-don't-bloat for backlogs and lists.
- Master guide: added "Boot light, load on demand" to the traveling best practices; digest folded into the journal practice.

## 2026-06-05

- **Named the method "Endurance"** and added this hub + changelog.
- **Claude wizard — mobile/portable rework:** your assistant now lives in claude.ai Profile preferences, so it works on the web and your phone with no Project required. Added a comfort-based setup path (simplest vs. a bit more memory), an upgrade ladder, a greeting intro + end-of-chat handoff, email-first phone-to-computer notes, and clearer "which device does what" guidance.
- **Self-update check:** the Claude boot file now checks this repo for new versions (monthly or on demand), and offers to walk you through any improvement — best-effort, and never applied without your OK.
- ChatGPT and monday.com wizards: still on the earlier mobile section — update pending.
