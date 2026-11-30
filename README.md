# Slotted

**Get your classes the second enrollment opens.**

Slotted is a startup prototype for Cornell students. It clicks enroll at your exact appointment time. If a class is full, it moves straight to the backup you ranked, so you wake up with a full schedule.

> This is a concept prototype built for a class project. The enrollment is simulated: nothing is submitted to any real system, and the courses and times are sample data. Not affiliated with or endorsed by Cornell University.

## Try it

Open `index.html` in any browser. You don't need to install or build anything.

If GitHub Pages is turned on for this repo, the live site is at
`https://<your-username>.github.io/slotted/`

## What the demo does

- **Ranked cart with backups.** Each course has a chain of backups: another section, or a different course that fills the same requirement. You can add courses and backups, reorder them by priority, and remove them.
- **Enrollment day simulation.** Set your appointment time and a demand level, then press *Run enrollment*. A clock counts down to the second the window opens, and a live log shows each attempt to the millisecond.
- **Automatic fallback.** When a class is full, Slotted tries the next backup right away.
- **Time-conflict checks.** A backup that overlaps a class you already got is skipped.
- **Weekly schedule.** The result fills in a week view. Green means first choice and orange means a backup was used.

## Demand levels

The dropdown controls how likely each class is to be full in the simulation:

| Setting | What happens |
|---|---|
| Quiet add/drop | Most first choices have seats |
| Normal pre-enroll | Some classes fill and a backup gets used |
| Brutal | Most first choices are full, so the backups do the work |

The last backup in each chain always has a seat. The demo only comes up empty for a course when that backup clashes with a class you already got.

## How it's built

It's one self-contained HTML file with plain HTML, CSS and JavaScript, and it has no dependencies. Fonts load from Google Fonts. Your cart is saved in your browser's `localStorage`.

## How a real version would work

A real launch would be built with the University Registrar through an official integration, and it would use Cornell's own sign-in so Slotted never sees your NetID password. It would also respect prerequisites and permission-only classes. Slotted only clicks the button you'd click yourself.

## Use the code

You're welcome to fork it, copy it and remix it.
