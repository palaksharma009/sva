# Sva

A personal board for three areas — Shareerik, Adhyaatmik, Bauddhik — with a
breathing dot built in (the "Breathing dot" button on the About page, in both modes). Plain files, no build step. You sign in, and your data
follows you to every device.

## Guru and Shishya

The switch at the top sets the mode. It is one login used in two ways:

- **Guru** assigns: adds, changes, moves, completes and deletes sankalpas,
  goals and tasks (with their days, times, repeats, reminders and timers) and
  sets the areas.
- **Shishya** (the student) sees everything that was assigned and can only say whether it was
  done: tick, untick, tap a day's circle, open the timer. Nothing else can be
  changed.

Both see the pictures and Progress. The **Guru PIN** button on the About page (Guru Mode) sets a PIN
for Guru Mode: a device that was never switched to Guru then opens as Shishya,
and switching to Guru asks for the PIN. "Forgot the PIN" removes it with your
account password. Guru and Shishya are the same account, so the PIN stops a
shishya from simply flipping the switch; it is not a second lock on the data.

## Sankalpas

Sankalpas and goals sit side by side in the top bar; each has its own pages and
its own picture. A sankalpa has no long-term or short-term goals: it is one thing you
resolve to do every day, for a number of days you choose (required). It has an
area and its colour, and can have a time, a reminder and a timer like a task.

- **Did it but could not tick it?** Each day of a sankalpa is a little circle
  on its card, and the circles up to today can be tapped. An empty one asks
  whether you did it that day; say yes and it is filled, and a sankalpa that
  had broken there carries on. A filled one asks the opposite and unticks it.
- Tick it each day. **Miss a day and it is broken at once**; "Take it again"
  starts it over from day one.
- **Complete it to its last day** and the picture grows by one. It then moves to
  **History**, as does a broken one once you take it again. **Hide**, beside
  the "Broken" heading, takes the broken ones off the page (**Show** brings
  them back).
- **The picture** is on screen the whole time on the Sankalpas page, and comes in two
  kinds; the switch under it changes between them, and both show the same
  progress:
  - **The lotus** (the usual one) starts with no petals, only its golden
    heart. Each completed sankalpa opens one more petal, spiralling out from the
    heart, until it is in full bloom at 1000. A petal takes the colour of its
    sankalpa's area, softened into a pastel; Settings can make the whole
    lotus one colour of your choosing instead.
  - **The yarn** is a tangled lump of thread in the three area colours, 1000
    tangles to begin with. Each completed sankalpa pulls one knot out and lays it
    down neatly on the coil around the lump.
- Both turn slowly by themselves, and you can drag them with the mouse or a
  finger to spin them. **Settings**, beside the switch, changes how the lotus
  is coloured, the number of petals / tangles, or starts the picture again.

## Run it

Open `https://palaksharma009.github.io/sva/` and sign in. (Double-clicking
`index.html` works too.)

## The app

- **Board** — what is on for the chosen day, one column per area. Click a task
  to see its details next to the board; tick it when it's done. A column shows
  what is still to do on the calendar for that day. Under it are two lists that
  stay shut until you tap them: **No date**, the tasks not on the calendar that
  are still to do, and **Done**, whatever is ticked for that day. The arrow beside an area's name shuts the whole
  column. All of this is remembered on the device.
- **The garden** — the picture on the goal pages. Every long-term goal still
  running is a flower, each short-term goal in it is a petal, and a petal is
  made of dots: one for every task. A dot is filled, in the colour of the
  task's area, while the task is done: a task with no date once it is ticked,
  a task on the calendar when you ticked it the last time it was due (today
  only counts once ticked). Miss it and the dot empties until you do it again.
  Tap a flower to open its goal's page.
- **History** — what is finished goes here, so the main pages only show what
  is still running. A task with no date moves here the day after you tick it; a
  task on the calendar after its last day. A short-term goal follows when all
  its tasks are over, a long-term goal when all its short-term goals are;
  "Continue it" gives a finished goal something new to do and brings it back.
  **Mark complete**, on any long-term or short-term goal, sends it to History
  yourself, with everything inside it: from the next day its tasks are off the
  Board, send no reminders and are not counted as missed. "Bring it back" in
  History undoes it.
  It also holds the completed sankalpas and the broken ones you
  have since taken again (a later sankalpa with the same name).
- **Areas** — the button in the top bar. The areas are yours: change a name or
  a colour, add an area, or remove one (what is in a removed area moves to the
  first one in the list). They apply in both modes and are saved with your
  data. The usual three take their colours from the top of `main.css` until
  you pick another here.
- **Progress** — a graph of your consistency over time, all areas
  together: how much of what was on the calendar you ticked off, over the 7 days
  up to each date, today included. Miss a day and the line drops; keep going and
  it climbs back. A task with no date counts on the day you tick it.
- **Shareerik / Adhyaatmik / Bauddhik** — where you set things up:
  long-term goal → short-term goals → tasks. Tap the title of a long-term or
  short-term goal (or the arrow beside it) to fold it shut or open it again.
  To move a long-term goal to another area, drag it onto that area's name in
  the top bar, or pick the area in the goal's Edit form (the way to do it on a
  phone). To move a short-term goal, drag it onto another long-term goal on the
  same page, or pick the long-term goal in its Edit form (which also reaches
  goals in the other areas).
- **A task's nature** can differ from its goal's area: breathing practice
  (Adhyaatmik) for a running goal (Shareerik). Set **Nature** in the task form.
  The task stays under its goal, shows in its nature's column on the Board, and
  is also listed at the bottom of that area's page.
- **A task** can go on the calendar (once, or repeating daily / weekly /
  monthly, every N, until a date or for a number of times), can have a
  reminder, and can have a timer.

Your data is kept in your account and a copy stays in the browser
(`localStorage`), so Sva works without signal and catches up afterwards.
Reminders only fire while the page is open in a tab.

## Login and sync

Sva is a public page, so the login is what keeps your data yours. It uses a
free Firebase project that you own:

1. [console.firebase.google.com](https://console.firebase.google.com) → **Add project**
   (Analytics can stay off).
2. **Build → Authentication → Get started → Email/Password → Enable**. Then
   **Users → Add user**: this email and password are your Sva login.
   Under **Settings → User actions**, untick **Enable create (sign-up)** so
   nobody else can make an account.
3. **Build → Firestore Database → Create database** (production mode), then
   **Rules** → replace everything with this and **Publish**:

   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /users/{uid} {
         allow read, write: if request.auth != null && request.auth.uid == uid;
       }
     }
   }
   ```
4. **Project settings → General → Your apps → `</>` (Web)**, register an app,
   and copy `apiKey` and `projectId` into `cloud-config.js`.

Those two values are not secrets; your password and the rule above are the lock.
Sign out is on the About page. If two devices change things at the same time,
the most recent change wins.

## On a phone

Sva needs a web address to open on a phone. With GitHub Pages switched on for
this repo (Settings → Pages → Deploy from a branch → `main`, `/ (root)`), it
lives at `https://palaksharma009.github.io/sva/`.

Open that address in Chrome or Samsung Internet, then use the browser menu →
**Add to Home screen** / **Install app**. After that it opens like any other
app and works without signal.

Sign in with the same email and password and the phone shows the same data as
your computer. About → **Save a backup file** gives you a copy of your own.

| file | what it is |
|---|---|
| `manifest.webmanifest`, `sw.js`, `icon-*.png` | what makes it installable and usable offline |
| `index.html`, `main.css`, `main.js` | the app |
| `cloud-config.js`, `sync.js` | which Firebase project to use, and the login + sync |
| `lotus.js`, `yarn.js`, `anime.min.js` | the lotus and yarn pictures for the sankalpas, and the animation library it uses ([anime.js](https://animejs.com), MIT) |
| `garden.js` | the garden of flowers, the picture for the goals |
| `schedule.js` | the repeat rules ("does this task fall on this day?") |
| `dot.html`, `styles.css`, `app.js`, `config.js` | the breathing dot, unchanged |

# The breathing dot

Everything below is about the dot on its own: use the "Breathing dot" button on
the About page, or open `dot.html` directly.

The About page text is in `index.html`, inside `<template id="about-content">`.

(Optional: if you want the "keep the screen awake" setting to work, browsers only
allow that on `localhost`/https. Run `python -m http.server 8000` in this folder
and open `http://localhost:8000`.)

## Two ways to set it up

**`config.js`** — the defaults. Edit, save, refresh.

**The three dots** in the corner → *Settings* — the same options, live, while
the dot is breathing. Anything you change there is saved in your browser and
overrides `config.js`.

> Because of that override: if you edit `config.js` and the page ignores you,
> it's because you'd changed something in Settings before. Hit **Reset to file**
> in Settings and `config.js` is back in charge.
>
> Going the other way, **Copy config** in Settings gives you the current setup as
> code — paste it over `config.js` to make it the permanent default.

## The breath

A list of steps, played top to bottom, then looped:

```js
breath: [
  { label: 'Inhale', duration: 4, from: 18, to: 62, easing: 'sine'   },
  { label: 'Hold',   duration: 8, from: 62, to: 62, easing: 'linear' },
  { label: 'Exhale', duration: 8, from: 62, to: 18, easing: 'sine'   },
  { label: 'Hold',   duration: 4, from: 18, to: 18, easing: 'linear' },
]
```

| field | what it does |
|---|---|
| `duration` | seconds this step takes |
| `from` / `to` | dot diameter at the start / end of the step, as a % of the shorter side of your screen (1–100) |
| `easing` | `sine` (slow at both ends, best for breathing), `linear`, `in`, `out`, `inOut`, `hold` |

Rules of thumb:

- **Hold still** → put the same number in `from` and `to`.
- **No jumps** → each step's `from` should match the previous step's `to`. (The
  Settings editor keeps these in step for you automatically.)
- Add or delete as many steps as you like — four is just a common box breath.

**Freeze** parks the dot at one size and ignores the sequence entirely, for when
you just want something still to look at. **Space** does a softer version:
pauses wherever the dot happens to be right now.

## Everything else in `config.js`

- `colors` — background and dot, solid hex, nothing else
- `labels` — the words and the countdown; both **off** by default, so the page is
  a dot and nothing more
- `menu` — which corner the three dots sit in, whether they fade out when the
  mouse stops. Set `show: false` and the page is completely bare; **S** still
  opens Settings.
- `startDelay` — seconds of stillness before the first breath
- `keepAwake` — stop the screen sleeping (needs localhost/https, see above)

## Keys

| | |
|---|---|
| `S` | settings |
| `Space` | pause / resume |
| `R` | restart the cycle |
| `F` | fullscreen |
| `Esc` | close |
