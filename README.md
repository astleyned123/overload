# Overload — Lift Tracker

A weight training tracker that runs on your Android phone as a home-screen app.
All your data stays on your phone.

## What's in this folder

| File | What it does |
|---|---|
| `index.html` | The whole app (screens, exercise library, statistics) |
| `manifest.webmanifest` | Lets Android install it as an app with an icon |
| `sw.js` | Makes it work offline at the gym |
| `icons/` | App icons |

## Put it on your phone (one-off, ~10 minutes)

The app needs to live at a web address so Chrome can install it. GitHub Pages does this for free.

**1. Create the repository**
1. On a computer, go to [github.com](https://github.com) and sign in.
2. Click the **+** (top right) → **New repository**.
3. Name it `overload`, set it to **Public**, and click **Create repository**.

**2. Upload the files**
1. On the new repo page, click **uploading an existing file**.
2. Drag in **everything inside** this folder: `index.html`, `manifest.webmanifest`, `sw.js`, `README.md`, and the `icons` folder.
   Drag the files themselves, not the folder that contains them.
3. Click **Commit changes**.

**3. Turn on GitHub Pages**
1. In the repo, go to **Settings** → **Pages** (left sidebar).
2. Under **Build and deployment** → **Source**, choose **Deploy from a branch**.
3. Branch: **main**, folder: **/ (root)** → **Save**.
4. Wait 1–2 minutes and refresh. Your link appears at the top:
   `https://YOUR-USERNAME.github.io/overload/`

**4. Install on your phone**
1. Open that link in **Chrome** on your Android.
2. Tap the **⋮** menu → **Add to home screen** (or **Install app**) → **Install**.
3. Open it from your home screen. It now works offline.

> The repo is public, but it only contains the app's code. Your workouts are stored on your phone and never uploaded.

## Your week

**Program → Weekly plan** sets what each weekday usually is: a training day, cardio or rest. It repeats every week.

**Train** shows the week. Tap a day to see it. **Change** alters that one date only, and offers to swap two days
if the workout is already planned later in the week. Cardio is logged with an activity, minutes and a note.

## Logging a workout

Each set has its own weight and reps, e.g. 40 / 60 / 80 kg. The app starts each workout from the weights you last used.
It never changes them for you, so adjust the weight or reps whenever you're ready.

- **Grey reps** are from last time. Tap ✓ to log the same, or type over them.
- **One exercise at a time:** finished exercises move to the list pinned at the top and the next one opens. Tap any exercise to open it.
- **Number pad:** tap a weight or reps box. **Next** moves on, **Log set** ticks the set, **Same** repeats last time.
- **− / +** changes all working sets together.
- **Warm-ups:** tap a set's number to switch it to a warm-up (W), or tap **+ Warm-up**. Warm-ups are logged but
  don't count towards max weight, weekly sets or volume.

**Stats** track the maximum weight used for each exercise, whatever the reps.

## Fixing a past workout

**Stats → History**, tap a workout, then **Edit**. You can change weights, reps, sets, exercises, notes, the name and the date.
Your stats update when you save. You can also tap **Edit** on a finished day on the Train screen.

## Backups

Settings → **Back up now** → **Share to Google Drive**. The app reminds you every 7 days.
To restore on a new phone: install the app, then Settings → **Restore** → pick the backup file.

Clearing Chrome's site data, or uninstalling the app, deletes your history. Keep backups.

## Updating the app later

1. In `sw.js`, change the version, e.g. `overload-v1.10.1`, to a new number (e.g. `overload-v1.10.2`).
2. Upload the changed files to the repo (same **Add file → Upload files** page) and commit.
3. Open the app on your phone, close it, and open it again to get the new version. Your data is unaffected.
