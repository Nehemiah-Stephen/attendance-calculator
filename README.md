# Attendance Calculator

A small web app that answers one question: **how many classes can I skip before I drop below 75%?**

You enter your subjects, mark each class as attended or missed, and it tells you how much room you actually have — and how many classes in a row you need to attend to climb back if you're already short.

**[Live demo →](https://attendance-calculator-0flgl9.freebuff.site)** — no install, no sign-up, nothing to download.

Built by **Nehemiah**.

![Screenshot of the attendance calculator](screenshot.png)

There is a dark theme too, and the toggle in the header remembers your choice:

![The same page in dark mode](screenshot-dark.png)

## Why I built it

In my first semester I was doing the 75% attendance math in my head before every morning lecture, and getting it wrong. "I can miss this one, right?" is a question every student at my college asks, and nobody had a straight answer for it.

So I built the tool I wanted: open it on my phone, tap **Mark attended** or **Mark missed**, and see the real number instantly. It computes two things that are surprisingly easy to fumble by hand:

- How many classes in a row I can miss and still stay at or above the target.
- If I'm already below, how many classes in a row I have to attend to get back over the line.

I also wanted to finish something small and complete — a project with no sign-up, no server, and no rough edges — rather than a half-built big one.

## What it does

- Overall attendance percentage with a progress bar and a marker at the target line.
- A status badge per subject: **safe**, **one miss away**, or **below target** — colour coded so it reads in a glance.
- Plain-English advice, e.g. *"You can miss 5 more classes and still stay at or above 75%"* or *"Attend the next 4 classes in a row to reach 75%."*
- One card per subject with quick **Mark attended** / **Mark missed** buttons for daily use, plus +/− steppers to correct a mistake.
- Click a subject name to rename it, so the sample subjects can be swapped for your own timetable in seconds.
- Adjustable target (50–100%), so it works for colleges with different rules.
- Light and dark themes, with a toggle in the header; it remembers your choice and follows your system setting until you pick one.
- Everything is saved in the browser's `localStorage`. No account, no backend, no data leaves the device.

## How to run it

The app is plain HTML, CSS and JavaScript — there is no build step and nothing to install.

Because the JavaScript uses ES modules, it has to be served over HTTP (opening `index.html` directly from your file manager will not work). Pick any one of these:

```bash
# Python 3 (already installed on most machines)
cd attendance-calculator
python3 -m http.server 8000
# then open http://localhost:8000
```

```bash
# Node.js
npx serve .
```

Or, in VS Code, right-click `index.html` and choose **Open with Live Server**.

## Put it online yourself

The site is plain static files, so both Netlify and Vercel deploy it as-is — no build step and no settings to fill in. The whole thing takes about two minutes.

**1. Create the repo on GitHub**

Go to [github.com/new](https://github.com/new), name it `attendance-calculator`, and leave it empty (no README, no .gitignore). Then, in this folder:

```bash
git remote add origin https://github.com/YOUR-USERNAME/attendance-calculator.git
git push -u origin main
```

Before you make your own commits, set your identity — and run the last line once, so this first commit is credited to your account:

```bash
git config user.name "Nehemiah"
git config user.email "you@example.com"
# credit this first commit to you
git commit --amend --reset-author --no-edit
```

**2. Netlify** — [app.netlify.com](https://app.netlify.com) → **Add new site → Import an existing project → GitHub** → pick the repo. Leave the build command empty and the publish directory as `.`, then **Deploy**. Every push to `main` redeploys automatically.

**3. Vercel** — [vercel.com/new](https://vercel.com/new) → **Import Git Repository** → pick the repo. Framework preset **Other**, no build command. If it asks for an output directory, enter `.`. Then **Deploy**. Every push to `main` redeploys automatically.

`netlify.toml` and `vercel.json` are what tell each host to serve the folder as plain static files.

**4. Point it at the new address** — after the first deploy, update the live-demo link at the top of this README and the `og:url` / `og:image` tags in `index.html` to your new URL, so links you share show the right preview card.

## Project structure

```
attendance-calculator/
├── index.html          # page structure
├── styles.css          # styling, responsive layout, light and dark themes
├── js/
│   ├── math.js         # the attendance maths, pure functions only
│   └── app.js          # rendering, saving to localStorage, button handlers
├── test/
│   └── math.test.js    # tests for the maths, no framework needed
├── screenshot.png      # light theme screenshot
├── screenshot-dark.png # dark theme screenshot
├── netlify.toml        # Netlify: publish this folder as static files
├── vercel.json         # Vercel: static site, clean URLs
├── package.json        # only for `npm test`; no dependencies, no build
└── LICENSE             # MIT
```

## The maths, briefly

With `attended = a`, `held = h` and `target = t` (as a fraction):

- Current attendance is `a / h`.
- **Classes you can miss:** the largest `k` where `a / (h + k) >= t`.
- **Classes to attend to catch up:** the smallest `n` where `(a + n) / (h + n) >= t`.

Both are solved directly rather than by looping, so the numbers are exact even at the boundaries — including the awkward case where you sit exactly on 75% and one more miss tips you over.

## Tests

`js/math.js` has no DOM or storage code, so the rules can be checked in plain Node — no test framework, no dependencies:

```bash
npm test
```

`test/math.test.js` covers the cases that actually trip this maths up: sitting exactly on 75%, one class below it, and a subject with nothing held yet. It also checks the two promises the page makes in plain English — that skipping the suggested number of classes keeps you at or above target, and that one class fewer than the catch-up figure leaves you short — across a grid of targets and attendance histories rather than a single example.

## Built with

Vanilla HTML, CSS and JavaScript. No frameworks, no dependencies, no build tools.

## Ideas for later

- Pull the timetable from the college portal instead of typing subjects in.
- A "what if I miss the next 2 lectures" preview before deciding.
- Installable on a phone home screen as a PWA.
