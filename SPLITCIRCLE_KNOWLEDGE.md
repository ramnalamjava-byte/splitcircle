# SplitCircle — Master Project Knowledge Document

> **Instructions for AI Assistant:**
> Read this document completely to restore full context on the **SplitCircle** project.
> - Follow all **Non-Negotiable Rules** (especially backward compatibility and zero data loss).
> - When asked to update this document, output the complete updated Markdown with the new version number, changelog, and current status.

---

## 1. Project Identity & Goals
* **App Name:** SplitCircle
* **Developer:** Ram Nalam
* **Developer Entity:** `dura apps`
* **Current Production Version:** `v1.8.1`
* **Live Hosting URL:** `https://ramnalamjava-byte.github.io/splitcircle/`
* **Primary Goal:** A fast, offline-capable, real-time group expense-splitting Progressive Web App (PWA) hosted on GitHub Pages with a Firebase backend.
* **Roadmap Target:** Already battle-tested on a live friends' trip; currently being hardened for public launch on the **Google Play Store** (as a Trusted Web Activity / TWA).

---

## 2. Tech Stack & Repository Files
SplitCircle is intentionally built as a lightweight, zero-build-step PWA hosted on GitHub Pages:
* **`index.html`** — Complete single-file application (HTML, Tailwind CSS, inline SVGs, vanilla JS + Firebase v10+ modular ES SDK).
* **`manifest.json`** — Standalone PWA manifest (`start_url: "./"`, `scope: "./"`, `display: "standalone"`, `theme_color: "#4f46e5"`).
* **`sw.js`** — Service Worker (`CACHE_NAME = 'splitcircle-v2'`) using **Network-First with Cache Fallback** so the app opens offline while staying fresh online. Bypasses Firebase Auth/Firestore API domains so Firebase handles its own sync.
* **`icon-192.png` & `icon-512.png`** — Custom app icons (Rupee `₹` symbol inside horizontal lines on indigo background).
* **`privacy.html`** — *(Pending)* Public Privacy Policy page required for Google Play Store approval.

---

## 3. Firebase Configuration
* **Project ID:** `split-circle-a9a2f`
* **Auth Provider:** Google Sign-In (1-tap popup)
* **Database:** Cloud Firestore (with IndexedDB offline persistence enabled)

```javascript
const firebaseConfig = {
  apiKey: "AIzaSyBwKy0prsVWQiXRvhBDMlstEiyIOFLfGio",
  authDomain: "split-circle-a9a2f.firebaseapp.com",
  projectId: "split-circle-a9a2f",
  storageBucket: "split-circle-a9a2f.firebasestorage.app",
  messagingSenderId: "686071472646",
  appId: "1:686071472646:web:b327982f036095ac7e1987"
};
4. Data Architecture & Backward Compatibility (CRITICAL)
​Existing live groups and trip data exist in Firestore. Every code update MUST preserve 100% backward compatibility with zero data loss:
​1. Dual-Source Real-Time Expense Loading:
​Listen in real time to both groups/{groupCode}/expenses (subcollection) AND any legacy embedded expenses array on groups/{groupCode}.
​Merge, deduplicate, and track each expense's source (subcollection vs array) so editing, deleting, or resetting works cleanly on both.
​2. Activity Log Compatibility:
​Read both activityLog and activities fields on the group document (capped at latest 200 events).
​3. Cross-Device Group Sync (memberUids):
​Store memberUids (array of Google uids) on each group document to query where('memberUids', 'array-contains', user.uid) for the Home screen's "My Groups" list, with localStorage fallback.
​4. Strict User Identity Binding (memberBindings):
​Store memberBindings: { [uid]: "MemberName" } on the group document so settlement permissions are tied strictly to the logged-in Google user, never to the UI "Viewing as" selector.
​5. Non-Destructive Settlements:
​Marking a settlement as paid never deletes or resets expenses, Total Group Spend, Total Paid, or Your Share. It only records a settlement state/timestamp and displays ✓ Settled tags where applicable.
​6. Offline Persistence:
​Firestore uses persistentLocalCache with persistentMultipleTabManager + an in-memory sessionGroupCache for 0ms group switching.
​5. Implemented Features (as of v1.8.1)
​A. Authentication & Account Management
​1-tap Google Sign-In.
​Delete Account & My Data flow (in Settings & Account modal, with reauthenticateWithPopup fallback) for Google Play Store compliance.
​Links to ./privacy.html on Login, Home, and Settings screens.
​B. Home Screen ("My Groups")
​Lists all groups the user belongs to (synced via memberUids + localStorage fallback) with group code, member count, and total spend.
​Quick ✕ button to remove a group from the local Home list without deleting Firestore data.
​Create Group and Join Group flows.
​C. Group Dashboard & Navigation
​Instant 0ms Navigation: Opens immediately from sessionGroupCache or shows an animated shimmer skeleton until the first IndexedDB/server snapshot arrives.
​Offline & Sync Banner: Amber banner when offline (Offline — changes will sync automatically); indigo indicator while syncing local writes.
​Scalable "Viewing as" Dropdown: Compact <select> dropdown to handle large member lists; automatically hidden on the Settlements tab.
​Interactive Summary Cards:
​Total Group Spend: Scrolls smoothly to and highlights All Expenses.
​Your Contribution: Navigates to the Contributions tab.
​D. Expenses (Add, Edit, View, Custom Splits)
​View Mode vs. Edit Mode Everywhere: Tapping any expense card opens a read-only Expense Details modal (showing Equal/Exact badge, per-member share chips, and an Edit button). Tapping the pencil icon opens Edit Mode directly.
​Split Equally | Exact Amounts: Toggle in Add & Edit Expense with a live Assigned / Remaining bar, a Split Remaining quick-fill button, and total-match validation.
​E. Contributions Screen
​Member filter dropdown defaulting to the active user (individual members only—no All Members option).
​Clickable Total Paid badge scrolls to All My Spends; clickable Your Share badge scrolls to Shared Expenses (bottom section listing all expenses where the member is in splitAmong with their Share: ₹X badge).
​Shows You Will Get From and You Have to Pay To with ✓ Settled badges.
​F. Settlements Screen
​Clean, filter-free simplified Who Owes Whom view + Copy Summary (includes [SETTLED]) + Member Balances Breakdown.
​Receiver-Only Settlement: Mark Settled and Undo are enabled strictly when myBoundMember === transfer.to (verified via logged-in Google uid in memberBindings). Unbound users see a one-time "Who are you in this group?" binding banner.
​G. Group Settings & Activity Log
​Manage Members: Add members; safe deletion (blocked if the member is linked to any existing expense).
​Activity Log: Reverse-chronological timeline with All / Expenses / Members / Group filter pills tracking group creation, member add/delete, expense add/update/delete, settlements, resets, and restores.
​Backup & Reset: Export JSON, Restore JSON, and Reset All Expenses (which automatically downloads splitcircle-{groupCode}-backup-{YYYY-MM-DD}.json before clearing).
​6. Version History
​v1.4.0: Added Home "My Groups" list, My Contribution screen, Settlements member filter, shared financial engine.
​v1.5.0: Added Activity Log, safe member deletion, PWA setup (manifest.json, sw.js, custom Rupee PNG icons).
​v1.6.0 / v1.6.1: Moved filter to Contributions, added Shared Expenses section & clickable scroll badges, View vs. Edit mode, and fixed dual-source Firestore expense loading.
​v1.7.0 + sw.js v2: Added Firestore IndexedDB offline persistence, 0ms navigation with shimmer skeleton, offline/sync banner, and offline-capable Service Worker.
​v1.8.0: Added receiver-only non-destructive Record Settlement, Custom/Exact Splits, and Auto-Backup JSON before Reset.
​v1.8.1: Upgraded "Viewing as" to a <select> dropdown (hidden on Settlements), enforced memberBindings Google uid check for settlements, added memberUids sync, Delete Account flow, and Privacy Policy links.
​7. Current Status & Next Steps
​Immediate Next (Finish Step 3 — Public Readiness)
​1. Generate privacy.html for GitHub Pages.
​2. Generate updated Firestore Security Rules transitioning from the private email whitelist to public memberUids-based access control.
​Upcoming (Google Play Store Launch)
​1. Configure a custom domain (recommended over github.io) + .well-known/assetlinks.json.
​2. Enable Firebase App Check to protect Firestore quota from bots.
​3. Package the PWA into an Android App Bundle (.aab) using PWABuilder or Bubblewrap.
​4. Complete Google Play's 14-day Closed Testing (12 opted-in testers) before production release.
​Future Backlog Ideas
​Group currency selector (default ₹ INR, optional $, €, £).
​Export PDF statement.
​Move activityLog to a dedicated subcollection if group documents grow large.
​8. Working Preferences
​Deliver complete, copy-paste-ready files (index.html, sw.js, etc.) ready to commit directly to GitHub Pages.
​Never break existing features or alter Firestore paths/field names in a way that hides or deletes existing user data.
​Implement enhancements step-by-step so each release can be tested live.
