# GearLink

Rent camera gear, buy and sell gear, and hire creatives or repair technicians in Uganda.
A single-page web app (PWA) on GitHub Pages, with Supabase for sign-in, database and photo storage.

## Files
- `index.html`: the whole app. `idcheck.js`: on-device ID pre-check. `sw.js`: offline shell. `config.js`: switches (Google sign-in).
- `sql/`: the database. Every rule that protects member data lives here, so it can be reviewed and restored.

## Database: run the files in number order, once each
| File | Purpose | Safe to run again? |
|---|---|---|
| `01-first-install-v2-...` | Creates the tables and rules. **Deletes listings, bookings and chats. Never run it on a live project.** | No |
| `02` to `11` | ID check, AI report, market and badges, saves, photo storage, security, National ID hashing, Coming soon interest (09), Wanted board and condition photos (10), Premium and quotations (11) | Yes |

Not in this folder yet: the SQL for notices, payment records, message ticks and admin stats (app versions 14 to 27). Export it from Supabase and add it here as `09-...`.

## After each release
1. Upload the files to the repository with a message that says what changed, for example `v29: server-side National ID hash`.
2. Run any new file from `sql/` in the Supabase SQL Editor.
3. Reopen the app from the live link. The version shows in Profile.

## Security notes
- The `sb_publishable_` key in `index.html` is public by design. Never put a `service_role` key or a Google client secret in this repository.
- Sign-in, photo and ID rules are enforced in the database, not only in the browser.

## v34
- Run `sql/12-v34-voice-calls.sql` once in Supabase SQL Editor (creates the `calls` table with security rules).
- Voice calls: Call button in a chat. Works only while both people have GearLink open. Optional relay for networks that block direct calls: add `turn:{urls:['turn:HOST:3478'],username:'...',credential:'...'}` inside `window.GL` in config.js (use a free-tier relay account; these values are visible to anyone who opens the site).
- WhatsApp sharing: Gold/Premium turn it on in Settings. It only adds Send on WhatsApp and Share PDF buttons on receipts and quotations.
- Auto-reply: run `sql/13-v34-auto-reply.sql` once. Members set it in Settings > Quick auto-reply (off by default, 500 characters max).

## v35
- Run `sql/14-v35-guest-browsing.sql` once. Visitors can then browse without an account; GearLink asks them to sign up when they try to book, message, save, list, call or open Bookings/Profile.
- Guests see only: owner first name, region, photo, badge, rating. Exact addresses are hidden (area only).

## v36
- Ringtone for incoming calls and a ringback tone for the caller (made with the phone's audio, no files).
- Relay for blocked networks: create a free account at metered.ca, make an app, then put `turnApp` (your app name) and `turnKey` (your API key) in config.js:
  `window.GL={google:true,turnApp:'yourappname',turnKey:'YOUR_API_KEY'};`

## v37
- Run `sql/15-v37-call-ringing.sql` once (adds the "phone received the call" signal).
- Calls show Calling..., then Ringing... when the other phone really got it; if not, "not on GearLink right now" with Leave a message (posts a missed-call line in the chat).
- Pulsing rings round the profile photo while ringing; rings follow the voice during a call.
- Notices on Home are now small one-line rows.

## v38
- Stays signed in: the app retries loading your account at start (slow network) and never drops to guest if a saved login exists. App info shows "Saved login on this phone" and recent login events.
- config.js is NOT in this zip (it holds the relay password). Keep your existing config.js on GitHub.

## v39
- Run `sql/16-v39-calls-cleanup.sql` once (old call rows delete themselves).
- Fixes: WhatsApp button false error, receipt date, My badges safety.
- Settings > Voice calls: optional "Hide my internet address on calls" (uses the relay).
- config.js is NOT in this zip. Keep your existing config.js on GitHub.

## v41
- Call screen: Speaker button (loud speaker on/off, remembered). Talk time is saved in the chat when a call ends.
- Run `sql/17-v41-auto-reply-skip-call-notes.sql` once (auto-reply ignores the call notes).
- config.js is NOT in this zip.

## v42
- Run `sql/18-v42-online-status-and-auto-reply.sql` once.
- Auto-reply only when the member is not online in the app. Chat bubbles smaller (WhatsApp-like) with call cards (missed / received). Quotations also post a message in chat. Calls keep the screen awake.
- Speaker button: browsers cannot use the phone earpiece; the button switches between normal and quiet volume.
- config.js is NOT in this zip.

## v43-v45
New gear look: photo hero carousel (img/hero1-3.webp), round category icons, motion, glowing protection card. No SQL. Replace img/hero*.webp with your own photos (same names) to change the banner.

## v46
Chat redesign (photos, booking cards, tick/X), relay privacy automatic (switch removed). No SQL.

## v47
Me page tidy, sign-out confirm (returns to start screen with Google). No SQL.

## v48
Chat photo opens profile with listings; booking card/pill opens listing; banner swipe switches Rent/Hire/Buy page. No SQL.

## v49
Banner auto-slides; only user swipe changes the list.

## v50
Wanted board edit/reopen. Run sql/19-v50-wanted-edit.sql once.

## v51
Wanted board shortcut on Home/Creatives/Buy and sell.

## v52
Privacy (name on ID hidden) + admin Reports screen. Run sql/20-v52-privacy-and-reports.sql once.

## v53
Report alerts. Run sql/21-v53-report-alerts.sql; optional email: sql/21b template (fill values in Supabase only).

## v54
Admin can email/warn members. Run sql/22-v54-admin-email-members.sql.

## v55
Similar listings (You may also like) + icon purpose restored to any maskable. No SQL.

## v56
Admin member page: email, phone, checklist, email to finish registration. Run sql/23-v56-admin-member-contact.sql.

## v57
Badge request before registration + automatic email. Run sql/24-v57-badge-request-auto-email.sql.

## v58 - Restrict / blacklist members
Run `sql/25-v58-restrict-members.sql` once. Admin > Reports shows "Members with reports" (Flagged = more than 3 different reporters). Restrict (reason required) hides the member's listings from others and blocks booking, messaging, listing and Wanted posts; Lift restriction undoes it. Warnings use the existing Email button.

## v59 - One chat per person, trust score, vouch feed
Run `sql/26-v59-trust-and-vouch-feed.sql` once (needs SQL 25 first). Messages: all chats with one person are one conversation, with "About: item" dividers. Trust score 0-100 with levels New / Trusted / Top trusted (new members can still rent anything). Owners can "Ask the community" about a renter; members who completed a booking with them can vouch (Me > Vouch feed). Share my trust card makes a PNG for WhatsApp. Condition photos are advised, not required.

## v60 - Updates (24-hour status), trust card link and photo
Run `sql/27-v60-status-updates.sql` once. Home shows a row of circles: tap + to post a photo of a product or service (caption and optional listing link). It disappears after 24 hours. The trust card now carries your profile photo and a link; tapping `?m=<member number>` opens that member's profile in GearLink. Fixed: `sw.js` had become empty since v45 (offline shell restored).

## v61 - Animated trust card
Share my trust card now makes a 6-second 9:16 video (ring draws, photo and tick pop in, numbers count up) plus the still picture. No new SQL.

## v62 - Trust card video fixed (full 6 seconds)
The card video is now encoded frame by frame (WebCodecs H.264, own MP4 writer), so it is always 6 s, 30 fps, 720x1280. The old recorder is kept only as a fallback. No new SQL.

## v62 package notes
Includes a new app icon (camera + chain link, orange glow, full-bleed so every phone shape looks right) and `config.js`. In `config.js` paste your Metered app name and key into `turnApp` and `turnKey` (copy them from your old config.js) before uploading, or voice calls fall back to direct connections only.

## v63 - Badges
Run `sql/28-v63-badge-emails-and-expiry.sql` once. Member badges: compact list, tap a name to show Blue tick / Silver / Gold / Remove / Details / Decline in a sideways-scrolling strip. Tabs: Asked, Have badges, Everyone. Giving a badge emails a congratulations with the member number. Requests older than 7 days from members with unfinished registration are cleared automatically and the member is emailed to ask again.

## v64
Desktop view. On a computer or large tablet (900px+ with a mouse, or 1000px+ tablets) the phone frame is gone: left side menu (Home, Creatives, Bookings, Messages, Profile + "List something"), pages up to about 1060px wide, gear in a 3-column grid, pop-ups centred, toast at bottom centre. Phones are unchanged. No SQL in this version.

## v65
Official GearLink Africa account: unique orange shield badge (only an admin can give it, to their own account via Me > Admin: official messages). Only that account can send official messages (to one member by number) and notices (to everyone). Names like GearLink, Official, Admin are reserved for everyone else. Chats show a safety line ("GearLink staff never ask for money, PINs or codes") with a Report this person button; the report list has "Pretending to be GearLink staff". Needs sql/30-v65-official-account.sql.

## v66 - Admin password
Run `sql/31-v66-admin-password.sql` once. It makes gearlinkafrica@gmail.com an admin. In the app: Me > Admin, create the password, then unlock with it (2 hours per sign-in). 5 wrong tries lock admin; the reset line is at the top of the SQL file.
The official GearLink Africa account (badge official + admin) now opens on a simple Admin screen with a locked state: "Enter password" asks for the admin password before any tool opens; "Lock admin now" locks it again. Menu is Admin + Messages only. SQL 31 also gives that account the orange shield badge (run sql/30 first).

## v67
"Use GearLink as an app" card on Home and Me (phones, only when not already installed) with an Install button (uses Chrome's install prompt, or shows the steps). Manifest has id + display_override standalone. No SQL.

## v68
Official account: change own photo on the Admin screen, "Live now" list (members with the app open in the last 2 minutes, admin only), one clean shield badge (no scalloped ring, no double badge), official messages look different in Messages (orange card + OFFICIAL tag), its profile shows no listings, rating, phone or trust score. Needs sql/32-v68-live-and-cleanup.sql (also deletes the official account's old chats, notices and listings).

## v69
Motion: tapping the banner button ("Hire a creative", "Rent gear", "Buy and sell") shrinks the banner up into a slim bar and the list pops up from below, scrolled into view; the small arrow on the slim bar brings the banner back. Off when the phone asks for reduced motion. Chats with the official account have no call or report buttons, and the official/admin account's own chats and profile views have none either. No SQL.

## v70
Tap a notice (the bar at the top of Home/Me) to read the whole message in a sheet; official GearLink Africa notices show an OFFICIAL tag. "Got it" dismisses it, "Open" goes to its link when it has one. No SQL.

## v71
Promote a listing: owner taps Promote (on the item page or on a card in Me), picks 7 days UGX 5,000 or 30 days UGX 20,000, pays by MTN MoMo or Airtel Money to the numbers set in staff_config (momo_mtn, momo_airtel, momo_name), enters the transaction ID. Admin sees it under Promotions, checks the money arrived and approves (starts now) or rejects with a reason; the member gets a notice either way. Promoted listings show first with a Promoted tag until the time ends. Needs sql/33-v71-promotions.sql. Transaction IDs cannot be reused.

## v81
Customer care has a Chat on WhatsApp button (number set in CARE.wa near the top of the script; opens WhatsApp with a message that includes the member's name and number). No SQL.

## v80
Gear Rescue is a small red button above the bottom bar, left of the + button (turns into a pulsing "Rescue on" while you have one open; a number shows when others need help). The big card on Home is gone; other members' open requests still show on Home. No SQL.

## v79
The SOS feature is now called Gear Rescue (button, texts and alerts). Re-run the two functions in SQL 38 (sos_post and sos_claim) to change the alert wording.

## v78
SOS (SQL 38): a verified member posts an urgent gear need. All verified members and members with active promotions get a notice, an official-account message and (if alerts are on) a phone alert. First "I have it" closes the SOS and opens a chat. Open SOS show on Home; 1 open SOS per member, 3 per day, 12 hour expiry.

## v77
Full screen for all: Full screen button (Me page) on devices that support it, installed app opens fullscreen (reinstall to apply), wide layout now starts at 768px wide (tablets, small laptops), not only big desktops. Live now (admin) lists who is connected right now plus the saved 2-minute list, and shows errors instead of hiding them. No SQL.

## v76
Better listings (SQL 37): kits (several items, one price, shown as a list), price hint while listing, portfolio links and a Free this weekend switch for creatives (with a filter chip), and a Share button that makes a picture card plus a link (?i=ID opens the listing).

## v75
Safer deals (SQL 36): full month calendar on every gear listing; owners can block dates; stolen gear list for admins (blocks listing a stolen serial and pauses matching listings); return reminders (day before, due day, 1 and 3 days late) as notices, sent when members open the app and every morning if pg_cron is enabled.

## v74
Restrict a member: choose a reason, a ready message appears, edit it, then it is sent by email and as an in-app message from GearLink Africa (SQL 35). Lifting a restriction has an editable message too.

## v73
Reports screen made simple. Each report is one tap-able row; the sheet shows reason, type, date, time, how long ago, who was reported, who reported, booking details and actions (view, email, restrict). Tapping a reported member lists every report about them. No SQL needed.

## v72
Promotion tiers renamed with benefits: Spotlight (UGX 5,000, 7 days: shown before normal listings, orange Promoted tag) and Premium (UGX 20,000, 30 days: above Spotlight, gold Featured tag, Featured row at the top of Home/Creatives/For sale). Automatic payment: the member enters their MTN or Airtel number, Flutterwave sends a request to the phone, the app waits and the promotion starts by itself (the database checks the payment with Flutterwave, no webhook, no server function). If the Flutterwave key is not saved the app falls back to the manual flow from v71 (numbers + transaction ID + admin approve). Needs sql/33 then sql/34-v72-automatic-promotions.sql, and a Flutterwave secret key saved in staff_config as flw_secret.

## v81 addition: terms on first sign-in
After a member signs in for the first time, a sheet shows the Terms of use, Safety and Payments text (from `POL`) with "I accept" / "No, sign me out". Acceptance is saved in the Supabase auth user metadata (`terms_at`, works on every device, no SQL) and in localStorage. It never shows again. Existing members will see it once.

## v82
Gear Rescue moved from the small pill by the + button to an animated card on Home, right of "Add update". It slides in once, the icon pulses and turns, and a short line explains what it does. No SQL.

## v83
Formal email wrapper (SQL 40) and clearer templates (registration, outside deals).

## v84
Admin home: grouped menu with waiting counts, three mini stats, new Promotions and Stolen gear icons, Lock/Full screen side by side, muted Sign out, no duplicate chat icon, friendly Live now message. SQL 42 creates the saved activity list (user_seen).

## v85
Home: search sits above the banner, banner is shorter (200px), the protection notice is one line and no longer repeats the List your gear button.

## v86
Home: "Picked for you" strip. Suggested = gear in the categories you saved or rented before; Trending = most viewed and saved in the last 14 days (SQL 43). Real listings only.

## v87
My listings redesigned: header with active count, List gear and Offer service buttons, listing cards with thumbnail, For sale/For rent, Active/Paused (tap to toggle), views, inquiries, listed days ago and Share. No SQL.

## v88
Me page takes its colour from your badge: Blue tick blue, Silver silver, Gold gold, no badge orange. Card border, avatar ring, stats, current tier, quick action icons and trust ring.

## v89
Me page redesigned (profile card with camera on photo, Edit profile and QR row, bigger Quick Actions tiles, current tier chip, merged Trust and vouching, one My Listings list with Promote, Help rows). The v88 badge colouring was removed: only Gold keeps its gold card as before.

## v90
GearLink ID such as GLA-UG-M1-Q84 (SQL 44, member_codes). M/F comes from the CM/CF start of the National ID; the last 3 characters show only after the ID is approved, otherwise 000. Shown on Me (tap to copy) and in admin lists.

(v90 update) The last 3 characters of the GearLink ID are now 3 letters made from a scrambled copy of the National ID, not the real ID characters.

## v91
Follow button on member cards and the rental resume (SQL 45). Home updates strip shows people you follow, members whose profile you opened recently (this phone) and owners of promoted listings, plus your own. Admin and official accounts skip ID registration (client and is_registered).

## v107
Fixed: Followers and Following page was blank (view was accidentally removed in v105).

## v106
Admin page: no descriptions, Sign out next to Lock admin, compact Live now that opens the list of who is online. Reports & Moderation page redesigned.

## v105
Notifications page redesigned: filters, icons, unread dots, times, Open buttons. SQL 48 updated (no dependency on a created_at column).

## v104
Voice notes in chat (SQL 50). Tap the mic, record up to 60 seconds, tap send. Private storage, only the two people in the chat can play them.

## v103
Admin: notice to everyone or chosen badge types (SQL 49). Follow button reads Unfollow when following.

## v102
Followers and Following page (SQL 48), notice when someone follows, desktop Renting/Lending box fixed (class clash), For sale tag shown once.

## v101
Chat: message box now covers the strip below it.

## v100
Chat: badge shown once (beside the name). Chat scrolls to the true bottom after fonts load.

## v99
Home: bell replaces the bookmark (notifications page, Saved items moved to Me > Quick Actions). New seal badge style (same tiers and rules). Wanted tabs are boxes.

## v98
Chat redesigned (header with avatar and menu, 'chatting about' intro, date lines, calm system notices, Seen label, View request button, pill composer).

## v97
Home banner starts small (tap the arrow to enlarge) and stops auto-sliding while the page is scrolled.

## v96
Removed the free-dates filter row from Home.

## v95
App icon, favicon, home-screen icon and email logo now use the flat logo (camera with chain). The old glossy logo is gone.

## v94
Home: Free today / This weekend / Pick dates filter. Wanted board has a Jobs tab (SQL 47). Handover and return photos now have a checklist.

## v93
Cancel and decline now ask "are you sure?" first. Friendly error screen instead of a blank page. Null-safety fixes. SQL 46: members only receive their own GearLink ID (admins see all).

## v92
Home: Renting/Lending moved into the logo row as a small switch (desktop keeps the wide one), more space above Search, Updates heading with a "Swipe for more" hint and edge fade when the row is full, updates slide in once per session, Gear Rescue and Wanted board side by side.

## v108
- Status updates: pick up to 4 photos at once, 4 a day. Step 1 create (photos, caption, listing link), step 2 review and post. SQL 51 makes the server enforce 4 a day.
- Listings: 1 to 10 photos, no fixed minimum of 4.

## v109
- Listings: 1 to 5 different photos. The same photo twice is blocked (visual fingerprint, also catches resized copies).
- Silver and Gold: AI photo check (category match, not-gear warning, suggested title and description). SQL 52 + a Gemini key typed in the SQL editor.

## v110
- AI photo check is optional: members press "Check my photo with AI". Works for gear and for services (creative). SQL 52 updated.
