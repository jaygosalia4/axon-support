# Privacy Policy — Axon

*Last updated: December 31, 2026*

## Overview

Axon ("the app", "we", "us") is a health app for iPhone that reads Apple Health data to calculate your Sleep, Recovery, Strain, and Readiness scores. This policy describes exactly what stays on your device, what leaves it, and under what conditions.

**The short version:** your scores are computed entirely on your device. Your health data never leaves your phone unless you explicitly choose to share it. We collect anonymous usage analytics (which screens you use — never health values). We do not sell your data. Ever.

## 1. On your device (never leaves your phone by default)

- **Apple HealthKit data** we read: sleep analysis and stages, heart rate and heart rate variability (HRV), resting heart rate, respiratory rate, blood oxygen (SpO₂), wrist temperature, VO₂max, workouts, active energy, steps, walking metrics, time in daylight, and environmental sound levels.
- **Dietary data from Apple Health** — calories, protein, carbohydrates, fat, fibre and caffeine — read **only if you ask us to**, from the Food tab. Axon does not request access to this data unless you tap that row, and it lets meals you log in another app (one that writes to Apple Health) appear in Axon without re-typing them. These values are read, shown on the Food tab, and nothing else: they are never uploaded, never included in the optional anonymized contribution below, and never sent to our analytics. **Axon writes nothing back to Apple Health**, so your entries in other apps are never changed.
- **Your calendar — times and counts only, and only if you turn it on** (Profile → Connections → Calendar). Axon asks for calendar access only when you tap that row. It then keeps, for each day, how many events you had, how many were meetings and how long they lasted, when the first started and the last ended, and whether an event ran past 20:00 or started before 08:00 — so it can show your week beside your scores. **Event titles, locations, notes and the people in them are never stored.** These day summaries stay on this iPhone: they are never uploaded, never included in the optional anonymized contribution below or in anything an AI assistant can read, and never sent to our analytics (which record only whether calendar access is on, never what your calendar holds). Turning it off in Axon deletes the stored days; you can also withdraw access in Settings → Privacy & Security → Calendars.
- **All four daily scores and every sub-score** — computed and stored on-device.
- **Daily check-in answers** (mood, energy, stress, meditation minutes).
- **Journal entries** (never uploaded, anywhere, under any setting).
- Your profile settings (age, height, weight, activity level).

**All scoring calculations run entirely on your device.** We do not write any data to Apple Health, and HealthKit data is never used for advertising.

## 2. Always-on: usage analytics (no health values), and the optional account

**Axon works without an account.** From v1.9.1, nothing about the app's core function — reading Apple Health and computing your four scores on your phone — requires you to sign in. Sign in with Apple is optional and lives in Profile → Account; it adds an invite code you can share and lets us answer your feedback. Anyone can send feedback, signed in or not (section 4). It does not back up, sync or restore your health history — your scores, logs and settings live only on this phone (Apple Health is untouched, and the last 120 days of scores rebuild from it on a fresh install).

**From every install, whether or not you sign in**, the following non-health data goes to our product-analytics service (PostHog, US Cloud):

- **Usage events:** which screens you view, which controls you use, session length, and device context (app version, OS version, device model, timezone). These events carry **no health values** — a check-in event records that you answered, never what you answered. *(From 2.3.6, only while goals are on)* a goal event records that a goal was done and your level, never what you were aiming for or what was measured. This is an enforced engineering rule, not a preference.
- **Install-level events:** that the app was opened for the first time, whether you were shown the sign-in option and from where, whether you tapped Sign in with Apple and the outcome (signed in / cancelled / did not complete — never the reason text), and once a day whether the app is being used anonymously or signed in.

While you are not signed in, these events are keyed by an anonymous identifier generated on your device by the analytics SDK — no account, no name, no email. The same non-health usage events are also written to our backend (Supabase, hosted on AWS) under a separate **random per-install identifier** generated on your device. That identifier is written only to records that carry no account and is never stored alongside your Apple identifier; these usage records carry no health values, no device context and no session identifier — only the event, the app version it came from, and that identifier. We use this to understand how many people who download the app reach their first score, and how many choose to sign in. The same identifier is attached to feedback you send without an account (section 4).

**When you sign in with Apple**, the following is added:

- **Account profile:** your Apple sign-in identifier, and your email/display name if you chose to share them with Sign in with Apple, plus the app version — synced to our backend.
- **Usage events** from that point are keyed by your Apple sign-in identifier in both systems (PostHog links the anonymous events on this device to that identity, as its identity model does; nothing is re-keyed on our backend, and the anonymous per-install records stay anonymous).

We use this to understand which features are used and to fix problems. PostHog is configured without session recording and without autocapture.

**Your network address.** Like any online service, the two services above see the network (IP) address each request comes from. **PostHog** keeps it with each usage event, together with the approximate place it points to (country and usually city), so we can see which countries Axon is used in. This is not your phone's location: Axon never asks for that. **Our backend (Supabase)** uses the address to stop abuse. To stop one source from flooding it with fake data, we count certain requests per address, such as records saved or an assistant connected. For this our database keeps only a one-way code made from the address with a secret value, and the count, never the address itself. The code is not stored with your account, your random identifiers or any health value, we use it for nothing else, and it is not in our safety copies (section 5). Old codes are deleted automatically, most of them after about a day.

## 3. Opt-in: anonymized health-data contribution (off by default)

In **Profile → Privacy** there is a toggle: **"Contribute anonymized health data."** It is **off by default**.

- When **off** (the default): no health metrics leave your phone. Full stop.
- When **on**: your daily metrics (scores, HRV, resting heart rate, sleep summary and stages, respiratory rate, SpO₂, wrist-temperature deviation, VO₂max, activity totals) and check-in values are uploaded under a **random contribution ID** generated on your device. This ID is not your Apple identifier, is not derived from it, and is never stored alongside it — contributed data cannot be linked back to your account or identity by us or anyone else.
- You can turn it off at any time; uploading stops immediately.

We use contributed data solely to improve Axon's scoring models.

## 3a. Opt-in: Connect Axon to my AI assistant (off by default)

In **Profile → Connections** there is a switch: **"Connect Axon to my AI assistant."** It is **off by default**, and nothing in this section happens while it is off. It lets an AI assistant you choose (for example Claude or ChatGPT) read your Axon record and, if you allow it, log entries for you.

- **What leaves your phone when you turn it on:** what Axon shows you, worked out on your phone from the Apple Health data and your own entries listed in section 1 — as daily summaries and the app's own results, never the raw samples. In full:
  - **Scores:** the four daily scores, every sub-score, and the text of each breakdown row the app shows (the reading, its verdict, and the note that explains a missing or partial value), plus which scores are still building a baseline.
  - **Sleep:** time asleep, efficiency, deep / REM / core / awake time, time in bed, bed and wake times, whether the night was entered by hand, naps (including ones you logged), and the night's stage-by-stage timeline.
  - **Heart, recovery and training:** HRV and resting heart rate with their 30-day baselines, overnight resting heart rate, workouts (minutes, calories, count, average workout heart rate) and training load (daily stress, fatigue, fitness, form).
  - **The other readings in section 1, as daily values:** respiratory rate (and its 30-day baseline), blood oxygen (SpO₂, including how many low readings), wrist-temperature deviation, VO₂max readings and your Fit Age, walking steadiness, speed and asymmetry, time in daylight, environmental sound level, steps, active and basal energy, and exercise minutes.
  - **Check-ins:** mood, energy, stress, anxiety, meditation minutes, the time you checked in, any note, the Mind score, and whether you journaled that day (never what you wrote).
  - **Food you logged in Axon:** each entry (meal, name, quantity, calories, protein, carbohydrates, fat, fibre, time), the day's totals, your maintain and target numbers, and net energy.
  - **Health warnings** Axon raised, in the app's words.
  - **Profile facts the scores depend on:** age, sex, height, weight, unit choice, nutrition goal, time zone, the app's current day (when your day starts and ends), whether an Apple Watch is providing readings, how far back the history goes, and the app version.
  The last 120 days are uploaded once, then each new or changed day.
- **What never leaves:** raw Apple Health samples, dietary data read from Apple Health (section 1), the words of your journal entries, your calendar, and your name, email or Apple identifier.
- **Under what identity:** a **random connection ID** generated on your phone and kept in its Keychain (on this iPhone only, never in a backup). It is not your Apple identifier, is not derived from it and is never stored alongside it. It is also separate from the contribution ID in section 3: the two random IDs are kept apart and never joined, by us or by the service. The copy is stored in our backend (Supabase, on AWS). We store only a one-way hash of the **connect key** shown to you once on your phone, never the key itself.
- **Who can read it:** an assistant can read the copy **only with the connect key** — only an assistant you give the key to, through Axon's connection service. Axon's operator can access its own database in order to run the service (keep it working, fix faults, delete what must be deleted), and never reads the copy for any other purpose. You decide which assistant and where it runs; what that assistant's provider does with what it reads is governed by that provider's own privacy policy. If you set up an assistant with a command-line tool (for example Claude Code), that tool stores the key in its own settings on that computer.
- **Logging for you (on by default, can be switched off):** your assistant can ask Axon to log a mood check-in, a meal or a nap. The request waits on our backend until your phone next updates, where the app applies it with the same rules as an entry you make by hand, or declines it with a reason the assistant can read. Requests are deleted with the copy.
- **Turning it off** ends the key and deletes the whole copy, every request your assistant made (applied or not) and the key records, in one step. If your phone is offline at that moment, it stops sharing at once and the deletion runs the next time it reaches our backend. **Erase / Delete Account** (section 5) deletes all of it too; if that cannot reach our backend, this iPhone keeps the connection ID (in its Keychain) and completes the deletion the next time it can.
- **If your phone stops updating it:** a connection that has not been updated from your phone for **45 days** ends by itself — the key stops working and the copy, the requests and the key records are deleted. A weekly check removes any that no assistant asked for in the meantime.
- **Signing in from an assistant (from 2.2):** if you add Axon to an assistant that signs in (for example claude.ai), the app shows you a one-time code; typing it on Axon's sign-in page lets that assistant use your connection the same way a key does. We keep the assistant's name, when it signed in and was last used, and one-way hashes of its access, never the codes or tokens themselves. Turning the connection off ends every sign-in; so does 45 days without an update from your phone.
- **Adding Axon from Claude's or ChatGPT's own list of connectors:** the assistant then reaches Axon through our own web address, which Vercel hosts and passes on to our backend. What the assistant asks for and what Axon answers go through Vercel encrypted on both sides of it. We store nothing there and have told it not to keep a copy; like any host it sees the network address of the caller, which is your assistant's provider.
- We keep only a daily count of how many reads and writes each connection made (under a one-way hash of the connection ID, with no health values), to protect the service from abuse and to know how many people use the feature.

## 3b. Opt-in: Friends (from 2.3, off until you set it up)

**Friends** lets you race people you invite. From 2.3.2 the race is the **Week score** (Monday to Sunday, out of 100, built from your Move, Sleep, Recovery and Mind scores for the week); in 2.3 and 2.3.1 it was the most workouts this week. Nothing in this section happens until you open Friends, sign in with Apple and pick a name. There is no search, no contact matching and no public profile: two people become friends only when one shares their code (as a link, a QR code or the 6 letters themselves) and the other enters it.

- **What leaves your phone:** the **name you type** (1 to 20 letters) and the **colour** you pick, and, while **Share my card** is on (it starts on), your **card**, worked out on your phone. The card holds exactly:
  - *(2.3 to 2.3.2 only)* your **Fit Age** (in years) and how much it changed **this month**. From 2.3.3 your Fit Age is **not shared**: the app sends it as empty, your friends never see it, and our backend keeps none, even one an older version sends;
  - your **workouts this week** (a count);
  - your **average sleep hours** a night: over the last 7 nights in 2.3 to 2.3.2 (only when at least 3 nights are on record); *(from 2.3.3)* over this week's nights so far, Monday to today;
  - *(2.3 to 2.3.2 only)* today's **Readiness** score and its word (for example "Steady"). From 2.3.3 your Readiness is **not shared**: the app sends it as empty, and your friends never see it;
  - *(from 2.3.2)* this week's **Week score** and its four parts: your **Move**, **Sleep**, **Recovery** and **Mind** scores for the week (each 0 to 100);
  - *(from 2.3.2)* your **exercise minutes this week**, your **average steps a day** this week, and **how many days you checked in** this week (a count from 0 to 7; never what you checked in, and never a journal entry);
  - *(from 2.3.3)* how your **HRV** and your **resting heart rate** compare with **your own normal** this week: two numbers, the average difference over the days that had a reading (HRV as a percentage above or below your normal, resting heart rate in beats per minute above or below it). They explain your Recovery score; they are not your readings themselves, and a week with no reading sends nothing;
  - *(from 2.3.3)* the same numbers for **today**, so you and a friend can compare today as well as the week: the date they describe, your **Today score** and its four parts (Move, Sleep, Recovery and Mind, each 0 to 100), today's exercise minutes, steps and workouts, last night's sleep hours, whether you checked in today (yes or no; never what you checked in), and how today's HRV and resting heart rate compare with your own normal;
  - *(from 2.3.4)* your **active calories**: a day average this week and today's so far (the energy Apple Health counts as active, in kilocalories). They are shown, never scored;
  - *(from 2.3.4)* your **Mind average when checked in**: the average of your Mind scores this week on the days you checked in (0 to 100; never what you checked in);
  - *(from 2.3.4)* which **version of the card** your Axon sends (a number), so a friend's app can say when yours needs an update instead of showing blanks;
  - *(from 2.3.6, only while goals are on)* your **level** (1 to 100), which counts the daily goals you have done in Axon. Never which goals they were, what you were aiming for, or what you missed. Switch goals off and your level leaves your card;
  - when the card was last updated.
  A value your phone does not have is sent as empty and your friends see "—", never a made-up number.
- **Past weeks** *(from 2.3.4)*: so you and a friend can see who won each week, your phone also sends each of your **finished weeks** (Monday to Sunday) since your first friendship, up to the last 26: the week's date, its **Week score** and its four parts (Move, Sleep, Recovery and Mind, each 0 to 100). Nothing else about the week. A friend sees only your weeks from the week you became friends onwards, and only while your sharing is on. Our backend also keeps when each week was last sent. A finished week can be corrected until the Wednesday after it ends; after that, what is stored stays as it was. Turning sharing off deletes your past weeks from our backend too; if you turn it back on, your phone works them out again from the scores it holds then and sends them.
- **What never leaves:** raw Apple Health samples, any score or reading not listed above, your mood or what you wrote in a check-in, your journal, your calendar, your location, your email, and your Apple identifier. Friends never see your Apple identifier; they see you under a random friend ID that means nothing outside Friends.
- **Who can see it:** only people you are friends with (at most 10), and your card only while your sharing is on. They see your name, colour and card. Nobody else, and no one can look you up.
- **Under what identity:** your **Apple sign-in identifier**, held on our backend (Supabase, on AWS). *(From 2.3.2)* you have **one permanent friend code** (6 letters), kept on our backend with your Friends profile so a friend can enter it at any time; **Get a new code** replaces it and the old one stops working at once (friends you already have stay). The one-time invite codes of 2.3 and 2.3.1 are stored only as a one-way hash, work once and expire after 7 days. We keep a daily count of codes accepted and wrong codes tried per person, to stop guessing.
- **Friend links** *(from 2.3.2)* look like `fyna.in/f/ABC123`. On an iPhone with Axon they open the app directly. In a browser they open a plain page on fyna.in (hosted by Vercel) that shows the code and the App Store link; the page makes no request of its own, stores nothing and carries no tracker. Like any website host, Vercel sees the request itself (your IP address and the address you opened, which includes the code).
- **Sharing a score card** *(from 2.3.2)*: the picture you share from Axon can carry your name and your friend code. It is made on your phone and goes only where you send it; a switch on the share sheet takes your name off.
- **Turning sharing off** deletes your card from our backend at once; your friends see "Paused". **Unfriending** someone removes the pair for both of you. **Signing out** keeps your Friends on our backend for when you sign back in; this phone forgets them.
- **Erase / Delete Account** (section 5) deletes your Friends profile, card, past weeks, friendships, open invites and counters.

## 4. In-app feedback, and its optional diagnostics

**Anyone can send feedback** (Profile → Feedback, or wherever the app asks for it), signed in or not. A report holds the category you pick, the message you write, and the app version. What you write is up to you — we read every message, so leave out anything you would not want us to see.

- **When you are signed in**, the report is stored with your Apple sign-in identifier, so we can reply.
- **When you are not**, the report is stored with the random per-install identifier described in section 2 — never your Apple identifier, name or email — so we cannot reply to it. We use that identifier only to keep one phone from sending more than five reports a day without an account, and to delete them when you erase Axon's data (section 5).

**Diagnostics (off by default, per report):** you can flip **"Attach diagnostic data"** for a report. If you do, that report includes your last 14 days of scores, recent app logs, and the app and iOS versions, so we can debug your issue. The attachment travels with that report — with your account if you are signed in, with the per-install identifier if not — and is used only for handling that report. The toggle applies to a single report at a time.

## 5. Account deletion — real and immediate

**Profile → Delete Account** (or **Erase everything on this phone** when you are not signed in) permanently deletes, in one action:

- all local data on your device (scores, check-ins, journal, settings, sign-in state), and
- all server rows tied to your account — profile (including email), usage events, feedback, logs — and any contributed health data under your device's contribution ID.
- any feedback this iPhone sent without an account, with its diagnostics, found by the per-install identifier (section 4).
- *(from 2.1)* everything held for **Connect Axon to my AI assistant** (section 3a) — the copy, the key records and any pending requests.
- *(from 2.3)* everything held for **Friends** (section 3b) — your name and colour, your card, *(from 2.3.4)* your past weeks, your friend code, your friendships, open invites and counters.

Deletion is executed by a dedicated server-side function; it is not reversible. You can also email us (below) for deletion.

**Our safety copies.** Once a day we make one encrypted copy of our database, so that a fault cannot lose everyone's data. A copy made before you delete still holds your rows until it is replaced: we keep the newest seven copies, delete an older one each time a new one is made, and iCloud keeps a deleted file for up to 30 more days. We open a copy only to check that it works or to repair the database. The copy for your AI assistant (section 3a) and app logs are never in them.

## 6. Third parties

| Service | What it receives | What it never receives |
|---|---|---|
| **Supabase** (supabase.com, on AWS) | Account profile, usage events (keyed by your Apple identifier when you are signed in, by the random per-install identifier when you are not), feedback (likewise), opt-in contributions, opt-in diagnostics; *(from 2.1)* while you keep it on, the copy for your AI assistant (section 3a), under its own random connection ID; *(from 2.3)* if you use Friends, your Friends name, colour and card (section 3b); *(from 2.3.2)* your permanent friend code; the network (IP) address of each request (section 2) | Health values outside the opt-ins; journal entries; your calendar; device context or a session identifier on the anonymous usage records |
| **Vercel** (vercel.com) *(from 2.3.2)* | When someone opens a friend link in a browser: the request for the page (IP address and the link, which includes the friend code). If you add Axon to an assistant from its own list of connectors: what the assistant asks for and what Axon answers, in passing only (section 3a) | Anything from the app itself; any health value outside an AI connection made that way |
| **PostHog** (posthog.com, US Cloud) | Usage events + device context, the network (IP) address and the approximate place it points to (section 2) — keyed by an anonymous per-device identifier until you sign in, by your Apple sign-in identifier after | Any health value; your email or name; journal entries |
| **Apple iCloud** (icloud.com) | Our encrypted safety copies of the database (section 5) | The key that opens them |

We do not sell, trade, or rent your personal information. We do not use your data for advertising. No other third parties receive your data.

## 7. Children's privacy

Axon is not directed at children under 13. We do not knowingly collect personal information from children.

## 8. Changes to this policy

We may update this policy periodically; material changes will be reflected by the date at the top. Continued use of the app after changes constitutes acceptance.

## Contact

For privacy questions or data deletion requests:

**Email:** support@axon-app.com
**GitHub:** https://github.com/jaygosalia4/Axon-Vital-Score

---

*Axon is built by an independent developer. Your health data stays yours — by default, it stays on your phone.*
