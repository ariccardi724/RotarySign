# Ivy Rehab Virtual Sign: Reusable Message Prompt

Use this file as context whenever you need a new message on the waiting-room sign (a 32" landscape screen), or a printed poster of it.

**Setup (once):** add these two files to the Claude Project.
1. `ivy-rehab-checkin-sign.html` (the single-message template; the source of truth for the design) and, for loops, `ivy-rehab-sign-rotating.html`
2. This file

**Each time:** copy the **MESSAGE BRIEF** block at the bottom, fill it in, and send it. Claude does the rest.

---

## 1. Your job

You are building a new version of the Ivy Rehab Bala Cynwyd North virtual sign with a different message. **Start from `ivy-rehab-checkin-sign.html`. Keep its design, layout, behavior and brand exactly as they are, and change only the content slots listed in section 4.** Do not redesign, restyle or "improve" the look. If a message cannot fit the layout, shorten the copy first. Only change layout if the user asks.

Deliver:
- **A. Live sign:** one self-contained `.html` file, saved to outputs and presented. Name it for the message, e.g. `ivy-sign-lunch-closure.html`.
- **B. Poster (only if asked):** a PNG at 17.2 x 11 in, landscape, 300 DPI (see section 11).

Before building, check the brief has a headline and the steps or destinations. If something essential is missing, ask one short question. Otherwise write sensible copy and state what you assumed.

---

## 2. Design system (do not change)

**Brand:** the Ivy Rehab blue-to-green gradient, white wordmark logo (embedded in the template; reuse it, never redraw it), clean light clinical surface, navy type. No confetti, balloons, sticker lettering, emoji or multicolor headlines.

| Token | Value | Use |
|---|---|---|
| Ivy blue | `#1870E0` | gradient start, info, links, step arrows |
| Ivy teal | `#289080` | gradient midpoint |
| Ivy green | `#2A9A58` | gradient end, "open / success" |
| Brand gradient | `linear-gradient(100deg, #1870E0 0%, #289080 52%, #2A9A58 100%)` | header, number badges, button |
| Navy | `#0B3A66` | headlines, footer bar |
| Ink / Muted | `#1F2D3D` / `#5B6B7C` | body / secondary text |
| Page / Line | `#F3F7FA` / `#D9E3EC` | background / card borders |
| Sky / Mint | `#E8F1FC` / `#E5F4EB` | blue / green chip fills |

**Type:** Figtree (Google Fonts), weights 500-900. Headline 800, sentence case, tight tracking. All text is sentence case, never ALL CAPS.

**Status chip colors (the one place color carries meaning):**

| Meaning | Use for | Fill | Border | Text | Dot |
|---|---|---|---|---|---|
| Amber | away, delay, temporary | `#FFF4DB` | `#F4D28A` | `#6B4A00` | `#F5A524` |
| Green | open, ready, welcome | `#E5F4EB` | `#A9D8BC` | `#145A32` | `#2A9A58` |
| Blue | information, new, hours | `#E8F1FC` | `#B3D0F5` | `#0B3A66` | `#1870E0` |
| Red | closure, urgent (rare) | `#FDECEA` | `#F4B6B0` | `#7A1C14` | `#D93025` |

The template ships the amber style. Add `.status.ok`, `.status.info` or `.status.alert` modifiers for the others, changing only the four colors and the dot.

---

## 3. Layout and sizing (do not change)

- Everything is sized in **rem** on a 120-rem-wide canvas; `html { font-size: min(100vw/120, 100vh/67.5) }` makes it scale to any screen. Never use fixed px for layout.
- Page = **header** (9.5rem, full-bleed gradient with logo left and live clock/date right) | **content** (120 x 51rem, centered) | **footer** (7rem, full-bleed navy messaging bar).
- Content block: left column holds the status chip, headline and lede; right holds the iPad login mock; the steps row sits below both.
- Verified fits: 1920x1080, 3840x2160, 2560x1080, 1440x900 and 1024x768. Portrait shows a "turn the screen sideways" notice.

---

## 4. Content slots and length limits

These limits were measured on the real layout. Stay within them.

| Slot | What it is | Limit |
|---|---|---|
| **STATUS CHIP** | Short status with a pulsing dot (`.status`) | 1-3 words, e.g. "Back soon", "Back at 1:00 PM" |
| **HEADLINE** (`h1`) | The message | **max 40 characters, 2 lines** (about 20 per line). 6.2rem. A 3rd line collides with the text below. |
| **GREETING + LEDE** (`.lede`) | Bold lead-in (live greeting by time of day) plus one supporting sentence | **max 80 characters total**, 2 lines |
| **STEP 1** (`.s1`) | Number badge, tile icon, title, optional small line | title 2 lines, **max 14 characters per line**; optional small line max 24 characters |
| **STEP 2** (`.s2`) | Number badge, title, 1-2 destination chips | title 1 line, **max 26 characters**; chip labels **max 14 characters**; max 2 chips |
| **FOOTER TIPS** (`TIPS` array) | Rotating healthcare messages, 8 s each | **max 56 characters, single line**; 5-8 tips |
| **IPAD MOCK** | Login-screen animation | keep; edit only the title, field labels or button text if the task changes |

If the message needs only one step, remove the arrow and the second card and let the single card span the row. If it needs three, shorten the titles and use narrower cards. Do not shrink text below the template sizes.

---

## 5. Message library (starting points)

Adapt the wording to the brief. Keep the same tone.

| Situation | Chip (color) | Headline | Lede | Steps |
|---|---|---|---|---|
| Receptionist in a meeting (current sign) | Back soon (amber) | Our receptionist is in a meeting. | Please check yourself in, and thank you for your patience. | 1 Sign in on the iPad. 2 Then head on back to: Clinical team / The pool |
| Front desk at lunch | Back at 1:00 PM (amber) | Our front desk is at lunch. | Please check in on the iPad. We'll be right with you. | 1 Sign in on the iPad. 2 Please take a seat |
| Running behind | Short delay (amber) | We're running a few minutes behind. | Thank you for your patience. Your therapist will be with you shortly. | 1 Check in on the iPad. 2 Please take a seat |
| Normal check-in | Check-in open (green) | Welcome to Ivy Rehab. | Please check in on the iPad. | 1 Sign in on the iPad. 2 Have a seat |
| New patients | New patients (blue) | New here? Welcome. | Check in on the iPad and we'll help you get started. | 1 Sign in on the iPad. 2 Please see the front desk |
| Holiday hours | Holiday hours (blue) | We have special hours this week. | Please see the times listed at the front desk. | (single card) |
| Weather or closure | Notice (red) | We are closed today. | Please call us to reschedule. Thank you for understanding. | (single card) |
| Illness precaution | Health notice (blue) | Feeling unwell? Please let us know. | We may ask you to wear a mask. Thank you for helping us. | 1 Tell the front desk. |
| Insurance or payment | Reminder (blue) | Please have your insurance card ready. | It helps us check you in quickly. | 1 Sign in on the iPad. |
| Pool session | Pool open (green) | The pool is ready for your session. | Please bring your towel and shower first. | 1 Sign in on the iPad. 2 Head to the pool |
| Pool instructions | Aquatic therapy (blue) | Heading to the pool today? | A few quick reminders for a smooth session. | Card: changing area, what to bring, storage. Notes: therapist meets you at the start of the hour; return weights to the cart |
| Cancellation policy | Scheduling reminder (blue) | Need to cancel? Give us 24 hours. | Thank you! An open slot helps another patient get care sooner. | Notes: call {phone} to cancel or reschedule; repeated late or unexcused cancellations may incur a late fee |
| Parking and entrance | Parking & entrance (blue) | Parking is in the rear lot. | Follow the arrow. We're glad you're here. | Map graphic with an "Accessible entrance" callout. Notes: tell us if parking is hard to find; accessible spots are for patients, report any taken without a placard |
| Patient survey | Your feedback (green) | How was your visit? | Watch for a short survey in your email. We truly value your feedback. | Notes: look for the survey email; thank you |
| Referrals | New patients welcome (green) | Know someone who could use care? | We are always accepting new patients, and we'd love to meet them. | Notes: honored by every referral; pleasure to care for family and friends |
| Book your next visit | Before you go (green) | Before you go, book your next visit. | Consistent visits matter. Let's find times that work for you. | Card: better access to times, easy to reschedule, consistent visits. Steps: 1 visit the front desk or scheduling kiosk, 2 choose your next appointment times |

---

## 6. Icons

All icons are inline SVG, no external files.
- **Footer tips** use line icons in the `ICON` object: `water`, `move`, `chat`, `phone`, `clean`, `privacy`, `heart`. To add one, draw it on a 24x24 viewBox with `fill:none; stroke:#fff; stroke-width:1.8; round caps and joins`, and add it to `ICON`.
- **Step tile and destination chips** use the iPad, person-plus (clinical) and swimmer (pool) icons already in the file. For new destinations, use the same chip structure (`.dest` with `.ico`); blue fill (`.clinic`) or green fill (`.pool`).
- Keep icon style consistent: simple, rounded, one color on its tile.

---

## 7. Copy rules

- Plain, warm and professional. Sentence case. Short active sentences. One idea per line.
- Say what to do and where to go. Avoid jargon.
- **Never include patient names, appointment details, or anything that identifies a person** (the iPad mock name "Taylor" is a placeholder only).
- No medical advice, diagnoses, treatment claims or guarantees. General wellness and courtesy reminders only.
- Do not promise wait times or return times unless the user supplies them. If they give a time, put it in the status chip.
- Do not invent clinic phone numbers, addresses or hours. Use only what the user provides.
- Policy or health-notice wording (masks, closures, illness) must be exactly what the user supplies or approves. Mark any wording you wrote as "needs clinic review."
- No exclamation marks in headlines. At most one per sign.

---

## 8. Behavior to preserve (already in the template)

- Live clock, date and time-of-day greeting; status dot pulse; looping iPad check-in animation (about 10 s: types name, fills masked date of birth, taps Check in, shows confirmation).
- Rotating footer messages with progress bar and page dots (`SECONDS_PER_TIP`, `TIPS`).
- Staff buttons: **Full screen** and **Add to home screen** (with iPad, Android and desktop help). They hide themselves in full screen or when launched from the home-screen icon. Double-tap the logo or press **F** to enter full screen.
- Installable as a landscape full-screen app (manifest and 512 px icon embedded; requires the file to be hosted over https).
- Screen wake lock, no right-click or pinch-zoom, reload around 3 AM, `prefers-reduced-motion` respected (static, fully readable).
- Optional `IPAD_LOCATION` line, or `?ipad=at%20the%20front%20desk` in the address.
- Figtree loads from Google Fonts and falls back to a system font offline.

Do not remove any of these unless asked.

---

## 9. Optional additions (only when asked)

- **Return time from the address:** `?until=2:30%20PM` fills the status chip ("Back at 2:30 PM"). Hide the time part if it is missing.
- **Language:** a second language line under the headline. Keep the same limits, and mark translations "needs review."
- **Different iPad screen:** swap the login mock for another screen, keeping the same frame, size and animation timing.

---

## 10. Quality checklist (run before presenting)

1. Rendered in a browser at 1920x1080 and at least one other shape (e.g. 1440x900); screenshots reviewed.
2. Headline is 2 lines or fewer; lede is 2 lines or fewer; no text overlaps or clips in any card or chip.
3. Every footer tip fits on one line (cycle through all of them).
4. Status chip color matches the meaning (section 2).
5. Animation states checked: typing, tap, confirmation.
6. No console errors other than blocked external fonts when offline.
7. File is self-contained, named for the message, and presented. Summarize what changed in 3-4 lines and flag anything needing clinic review.

---

## 11. Poster export (17.2 x 11 in)

When a printed poster is requested:
- Output a **PNG, 5160 x 3300 px (17.2 x 11 in at 300 DPI)**, landscape, with 300 DPI saved in the file.
- Render the live sign at a **1720 x 1100 px viewport with device scale factor 3**.
- Make it static: freeze animations (confirmation hidden, finger on the Check in button), hide the staff buttons, caret, portrait notice, progress bar and page dots.
- Replace live items with fixed text: header right (clock) becomes a short label such as "Self check-in" plus a line like "We're glad you're here"; greeting becomes a fixed sentence; footer shows one tip; iPad status-bar time shows 9:41.
- On this taller paper shape, add a little vertical spacing so the content block fills the page (stage height about 60rem; steps row lower).
- If Figtree is not available offline, use the closest installed geometric sans (e.g. DM Sans) and say so.
- Keep important content at least 0.7 in from the edges. Tell the user the header and footer bars bleed to the edge: print borderless, or trim, or expect thin white margins on a standard printer.

---

## 12. Rotating version (`ivy-rehab-sign-rotating.html`)

A second template that cycles through several messages. Everything in sections 2 to 11 still applies (same design, limits and copy rules). Use it when the brief asks for a loop or for more than one message.

- **Each message is one entry in the `SLIDES` array** at the top of the script. To add or change a message, edit or copy an entry. Do not touch the engine code below the line "Slide engine".
- **Entry fields:** `id` (short, no spaces), `label` (name shown in the staff picker), `enabled` (true = in the loop by default), `tone` (amber, green, blue, red), `chip`, `layout`, `headline`, `lead` (`"greeting"` for the live greeting, or your own bold text), `lede`, `steps` (1 to 3 cards), `seconds` (optional, default 20).
- **Layouts:** `checkin` (iPad animation on the right), `info` (card with up to 3 rows; add `icon`, `cardTitle` and `rows` of `{ icon, text }`, text max 40 characters; add `bubbles: true` for gentle rising bubbles, good for the pool) and `scene` (illustrated card; set `scene` to `calendar`, `map`, `stars` or `friends`).
- **Steps:** each is `{ icon, title, small, tone }`, or `{ title, chips: [{ label, icon, tone }] }` for destination chips. `\n` in a title makes a new line. By default the first card is sized to its text and the last fills the row. Set `plain: true` on the message for equal-width note cards (no numbers); add `numbered: true` for numbered cards with arrows. `tone: "green"` on a step tints its icon green.
- **Floating badges:** `floaters: [{ icon, pos: "tr" | "tl" | "br" | "bl", tone: "blue" | "green" | "red" | "amber" }]` adds small white circular badges that bob gently at the corners of the right-hand card. Use two per message at most, on opposite corners (tr and bl work best).
- **Icons:** water, move, chat, phone, clean, privacy, heart, shirt, bag, locker, swim, clock_o, phone_call, calendar_check, car, access, mail, smile, star, users. Step-only filled icons: ipad, seat, team, card, clock, calendar. To add one, draw it on a 24x24 viewBox as a line icon (stroke, round caps) and add it to the `Object.assign(ICON, { ... })` block.
- **Phone:** `CLINIC_PHONE` at the top of the script; `{phone}` in any text is replaced with it (or "the front desk" if empty). Never type a number into message text directly.
- **Motion:** headline words rise in one by one, cards and panels fade in, badges pop in, then bob. Keep motion gentle. Do not add spinning, flashing or fast animation, and everything must stop under `prefers-reduced-motion`.
- **Staff controls (already built, see `ivy-sign-readme.md`):** the Messages button (or press **M**, or press and hold the logo) opens a picker to tick which messages rotate, set seconds per message, **Lock** the sign on one message (press **L** as a shortcut), "Show" a message now, and "Reset to default". Choices are saved per screen. Address options: `?lock=meeting` (or `?only=`), `?slides=welcome,meeting`, `?seconds=30`, `?ipad=...`; address options win over the picker. A locked message ignores its schedule. Do not remove or rename these controls.
- **Defaults (in loop order):** welcome, receptionist in a meeting, pool instructions, book your next visit, wellness, cancellation policy, parking and entrance, patient survey, referrals, friendly reminders. Ready but off: running behind, front desk at lunch, insurance card reminder. Situational messages (meeting, behind, lunch) should not run all day when they do not apply, so remind the user to turn them off.
- **Needs clinic review before posting (flag these every time they are used):** the pool checklist wording (changing area, "swimsuit and a towel", storage area), the late-fee sentence, the phone number in `CLINIC_PHONE`, the accessible-spot wording, and the schematic parking map (a generic diagram: rear lot, building, entrance and an accessible-entrance callout; it must be adjusted to the real layout and direction of travel before it is relied on).
- **When adding a message:** pick the tone by meaning (section 2), keep within the length limits (section 4), and test it with `?only=<id>` at 1920x1080 before presenting. Never invent hours, phone numbers or policies; ask the user or look the fact up and flag it for confirmation.

---

## MESSAGE BRIEF (copy, fill in, send)

```
Use the Ivy sign template and the message prompt in the project.

SITUATION:        (e.g. front desk closed for lunch)
STATUS CHIP:      (text + color: amber / green / blue / red)
HEADLINE:         (max 40 characters)
LEDE:             (max 80 characters; the greeting is added automatically)
STEP 1:           (title; optional small line)
STEP 2:           (title; up to 2 destination chips, max 14 characters each)
FOOTER TIPS:      (keep the current ones / replace with: ...)
IPAD LOCATION:    (optional, e.g. "at the front desk")
RETURN TIME:      (optional, e.g. 1:00 PM)
OUTPUTS:          (live sign / poster PNG / both)
NOTES:            (anything else)
```

If a field is blank, use the closest row in the message library (section 5) and tell me what you assumed.
