# Med Tracker · v2.2

A medication timing tracker with the look and sounds of the **Decimal Clock** app. Log a dose and the app shows where you are on its curve right now: **coming up**, **peak**, or **coming down**. It's for medications whose effects play out over hours, such as dextroamphetamine or alprazolam.

It's a single `index.html` with no build step and no server. It runs in Safari, Chrome, or Firefox, and you can add it to an iPhone or iPad Home Screen.

> Med Tracker is a personal log, not medical advice. The curve is drawn from the timings you enter, not from your body.

## First launch

The first time you open Med Tracker, you see only one screen: **Link Your Repository**. The app keeps your log in a private GitHub repository you own, so you link one before anything else (see [Storing your log on GitHub](#storing-your-log-on-github)). Once it's linked, the app opens on the **Now** tab and stays linked on that device.

## Tabs

There are three tabs, plus a **gear** button in the top-right corner for Settings. Tap the gear again to go back to the tab you were on.

| Tab | What it does |
| --- | --- |
| **Now** | A clock (Segment, Digital or Analog) and one card for each active dose. Each card shows its phase, a countdown to the next phase, and a graph. The graph shows the come-up (yellow), the peak (red) and the come-down (blue), with a **NOW** marker at the current time. |
| **Dose** | Enter the name, dose and an optional note, and optionally mark it **Instant release** or **Extended release**. Choose an **icon** and the **route of administration** (see below). Then enter the three timings: **time till peak**, **how long the peak lasts**, and **how long it fades after the peak**. A preview graph updates as you type. Leave **Taken just now** on, or turn it off to enter an earlier time. A time later than now counts as yesterday. Turn on **Save this medication** to keep its name and timing for next time. |
| **History** | Every dose, grouped by day, each with its icon. Each day has a chart of what was active through the day, colored by medication. **Again** refills the Dose tab with that dose. **×** removes it. |
| **Settings** (gear) | Time format (Decimal, 12 hour or 24 hour), phase alerts and their sound, button sounds, the GitHub repository, and a JSON backup. |

### Icons

Each medication gets an icon, shown on the Now cards, in the saved list, in History and on the alert screen. There are 15 shapes:

- **Tablets:** round, scored, oval, caplet, triangle, diamond, square, rectangle, pentagon, hexagon, octagon and shield
- **Capsule:** each half has its own colour (**First half** and **Second half**)
- **Softgel**
- **Nasal spray bottle**

Pick from 15 colours, or tap the rainbow square to choose any colour. Picking the nasal spray switches the route to **Intranasal**. Going back to a pill from the spray switches it back to **Oral**.

### Release profile

There are two switches under **Dose**: **Instant release** and, below it, **Extended release**. You can only turn on one at a time: turning on Extended release turns Instant release off, and the other way round. With one turned on, a small **IR** (yellow) or **ER** (blue) tag appears next to the medication's name. It shows on the Now card, in History, in the saved list and on the alert screen. With neither on, nothing about the release profile is shown.

### Route of administration

The choices are Oral, Sublingual, Buccal, Intranasal, Inhaled, Transdermal, Rectal, Intramuscular, Intravenous, Subcutaneous and Topical. Choose **Other** to type in any other route. The route shows on the Now card, in History and in the saved list.

### Saved medications

Saved medications appear at the top of the Dose tab. A saved medication keeps its name, timings, icon, route and release profile, but **not the dose amount**, so you enter a fresh dose each time. Tap one to fill in the form; the cursor goes straight to **Dose**. Tap **×** to remove it from the list. (**Again** in History is different: it repeats that exact dose.) Each active dose card on the Now tab also has a **Saved** switch next to **Remove**, so you can save or unsave a medication from there. Removing a saved medication never touches your history.

A saved medication is identified by its **name, release profile and route together**, so several formulations of the same drug can sit in the list side by side — for example dextroamphetamine IR and ER, or the same medication taken orally and sublingually. Saving a combination that is already in the list, with different timings or icon, opens a small **Already Saved** menu: **Replace** updates the previous entry, **Cancel** leaves everything as it was. Saving the exact same combination again changes nothing and asks nothing. The **Saved** switch on a Now card follows the same rule: it saves or unsaves that exact formulation and route, never a different one.

### Time formats

In **Decimal** a day has 10 hours of 100 minutes of 100 seconds, so 5:00 is midday. Durations follow the same format. One decimal hour is 2 h 24 min, and one decimal minute is 86.4 seconds. If you switch the time format while filling in a dose, the values convert automatically.

### Sounds and alerts

Every button makes the same mechanical click as the Decimal Clock. The phase alerts use its four alarm sounds: **Chime**, **Bell**, **Pulse** and **Digital**. Alerts fire when a dose reaches its peak, when the come-down starts, and when it has worn off. Some sounds are new but in the same style: a rising chime when you log a dose, a two-step blip for the save switch, a falling tone when you remove something, and a soft bell after **Sync Now**. The **Already Saved** menu adds three more in the same family: a soft two-note prompt when it opens, a quick up-down-up chime on **Replace**, and a gentle falling tone on **Cancel**.

Alerts only play while the app is open. Phase changes that happened while it was closed are skipped, so you don't get a burst of late alerts.

## Storing your log on GitHub

Setup works as in MD Notes: you give the app a fine-grained access key for **one private repository you own**. The key is stored only on your device. The app talks directly to `api.github.com`, with no server in between.

1. On github.com, create a **private** repository, for example `my-meds`.
2. Open **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
3. Under **Repository access**, choose **Only select repositories** and pick that repository.
4. Under **Permissions → Repository permissions**, set **Contents** to **Read and write**.
5. On Med Tracker's first screen, paste the key, enter `owner/repository` (the list suggests your repositories), and tap **Link Repository**.

The repository can be brand new and empty: the first save sets it up. Anything already in the repository is downloaded, so your full history appears on a new device straight away. If something's wrong, the app explains what and how to fix it, and stays on the first screen. For example, the key might only allow reading, might not include the repository, or the branch name might be wrong. You can paste the repository as `owner/name` or as a github.com link.

**Settings → GitHub Repository** shows the linked repository, with **Sync Now** and **Unlink**. Unlinking takes you back to the first screen so you can link another repository. Your history stays in the old repository.

### Files in the repository

```
medications.json        your saved medications (no dose amounts)
doses/2026-12.json      every dose taken in December 2026 (one file per month)
```

Both are plain, readable JSON. Times are Unix milliseconds, and the timings are in milliseconds. Each record also has a `route`, a `release` (`"IR"`, `"ER"` or empty) and an `icon` (`shape`, plus `c1` and `c2` colours; `c2` is the capsule's second half). Each record has an `id` and an `updated` time, so several devices can log to the same repository. When two devices disagree about a record, the newest edit wins. A removed dose stays in the file as a short `"deleted": true` entry, so the removal reaches every device.

### When it saves

Changes are saved a few seconds after you make them. The app also pulls changes when it opens, when you come back to it, and every two minutes while it's open. The line at the bottom of the page shows one of these states: `saved to GitHub …`, `waiting to save…`, `saving to GitHub…`, `offline · N waiting`, or `GitHub error`. Tap it to see the error.

## Hosting

Turn on **GitHub Pages** for this repository: **Settings → Pages → Deploy from a branch**, then pick the branch and the `/ (root)` folder. Open the page in Safari, then use **Share → Add to Home Screen**. The Home Screen icon is `icon.png`.

Keep your log in a **separate private repository**. A repository that hosts a page on GitHub Pages is usually public.
