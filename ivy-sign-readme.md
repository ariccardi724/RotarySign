# Ivy Rehab Rotating Sign: Quick Guide

**File:** `ivy-rehab-sign-rotating.html` (one file, nothing else needed). Open it in a browser on the screen.
Settings are **saved on each screen separately**, so every screen can run its own set of messages and timings.

---

## 1. Start it up
| Want to... | Do this |
|---|---|
| Go full screen | Click **Full screen** at the top, or press **F** (or double-tap the logo) |
| Install as an app | Click **Add to home screen** and follow the steps (needs the page to be on an `https://` web address) |
| Open the settings | Click **Messages** at the top, or press **M**, or **press and hold the logo** for about a second (works in full screen) |

---

## 2. Staff settings window (the **Messages** window)
Everything here is saved on that screen and survives restarts.

- **Include / exclude:** tick the box next to a message to put it in the loop, untick to remove it.
- **Seconds per message:** type a number (5 to 300) in that message's box. Leave blank to use the default.
- **Show each message for ___ seconds:** one default time for every message that has no time of its own.
- **Lock:** press **Lock** next to a message and the sign stays on it and stops rotating. A yellow bar at the top shows what is locked. Press **Unlock** to resume the loop. (Shortcut: press **L** to lock or unlock the message on screen.)
- **Show:** jumps to a message right now. The loop continues from there.
- **Reset to default:** clears all saved choices on this screen and goes back to the file's settings.
- **Arrow keys** (left and right) step through the messages.

---

## 3. Different settings for each screen (web address options)
Add options to the end of the web address. Join several with `&`. Options in the address **always win** over the Messages window.

| Add to address | What it does |
|---|---|
| `?lock=pool` | Lock the screen on one message (same as `?only=pool`) |
| `?slides=welcome,pool,survey` | Run only these messages, in this order |
| `?seconds=30` | Show every message for 30 seconds |
| `?ipad=at%20the%20front%20desk` | Adds "at the front desk" under "Sign in on the iPad" |

**Examples**
- Waiting room: `...rotating.html?slides=welcome,wellness,survey,referral,healthy&seconds=25`
- Pool entrance: `...rotating.html?lock=pool`
- Front desk when the receptionist is out: `...rotating.html?lock=meeting`

**Tip:** open the address with the options **first**, then choose **Add to home screen**. The installed app remembers those options and uses them every time it starts.

**Message IDs:** `welcome`, `meeting`, `pool`, `nextvisit`, `wellness`, `cancel`, `parking`, `survey`, `referral`, `healthy`, `behind`, `lunch`, `insurance`.

---

## 4. Which setting wins
**Which messages play:** a lock (address or window) beats everything. Next an address `?slides=` list, then the choice saved in the Messages window, then `enabled: true` in the file.

**How long a message stays:** `?seconds=` in the address, then the time set for that message in the window, then `seconds:` on the message in the file, then the "for ___ seconds" default in the window, then `SECONDS_PER_SLIDE` in the file (20).

> If you edit `enabled` in the file but a screen still shows the old set, that screen has a saved choice. Open **Messages** and press **Reset to default**.

---

## 5. Permanent changes (edit the file)
Open the file in any text editor. At the top of the script you will find clearly labeled settings.

| Setting | What it is |
|---|---|
| `SECONDS_PER_SLIDE` | Default time per message (20) |
| `CLINIC_PHONE` | Phone number shown on the cancellation message. **Please confirm it is correct.** |
| `IPAD_LOCATION` | Optional "where the iPad is" line |
| `SLIDES` | The messages. Edit the words, or copy one to make a new message |
| `TIPS` | The rotating messages in the bottom bar |

**Make a message appear only at certain times** by adding to its entry:
```js
hours: [11, 14],            // only 11 AM up to 2 PM
days: [1, 2, 3, 4, 5],      // Monday to Friday (0 = Sunday)
from: "2026-12-24", to: "2026-12-26",   // only between these dates
```
Example: the lunch message only at midday on weekdays:
```js
{ id: "lunch", enabled: true, hours: [11, 14], days: [1,2,3,4,5], ...rest of the message... }
```
Schedules use the **screen's own clock and time zone**. A locked message ignores its schedule.

**Change a time for one message:** add `seconds: 40,` to its entry.
**Turn a message on or off by default:** `enabled: true` or remove it.

---

## 6. Good to know
- Messages like **"Receptionist in a meeting"**, **"Running behind"** and **"Front desk at lunch"** are only true some of the time. Untick them (or use a schedule) when they do not apply.
- Check the wording marked for clinic review: the pool checklist, the late-fee line, the accessible-spot note, the phone number, and the parking map (it is a generic diagram, not your exact layout).
- The sign reloads itself around 3 AM and keeps the screen awake. It needs internet at least once to load its font.
- Saved settings live in that browser. Clearing browser data, or using a private window, resets them.
- The changes you make in the Messages window do not change the file. To make a change for **all** screens, edit the file and re-upload it.
