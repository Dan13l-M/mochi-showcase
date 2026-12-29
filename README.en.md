[Español](README.md) · **English**

# Mochi

<img src="docs/img/mochi.webp" width="180" align="right" alt="Mochi, a round, mint-green, smiling pet">

An Android planner with a virtual pet. It brings together tasks, calendar, money, medications and gym. Mochi delivers the reminders and celebrates what you finish, without scolding.

It works with no account and no internet: data is stored encrypted on the phone.

**[See the project page](https://dan13l-m.github.io/mochi-showcase/?lang=en)**, with more screenshots and interactive diagrams.

> The code is private. This repository only presents the project. Screenshots use made-up data, and the app is in Spanish.

## Screenshots

| Today | Calendar | Mochi | Gym |
|---|---|---|---|
| ![Today in Matcha](docs/img/hoy-matcha.webp) | ![Calendar in Matcha](docs/img/agenda-matcha.webp) | ![Mochi in Matcha](docs/img/mochi-matcha.webp) | ![Gym in Matcha](docs/img/gym-matcha.webp) |
| ![Today in Night](docs/img/hoy-nocturno.webp) | ![Calendar in Night](docs/img/agenda-nocturno.webp) | ![Mochi in Night](docs/img/mochi-nocturno.webp) | ![Gym in Night](docs/img/gym-nocturno.webp) |

Top: the Matcha theme with Felt cards. Bottom: Night with Bubbles. Finance is missing because the app blocks screenshots on that screen.

## What it does

| Module | Function |
|---|---|
| Today and Calendar | Tasks with steps, repeats and reminders; Mexican calendar with holidays and observances |
| Finance | Accounts, expenses, cards, instalments, savings pots and investments |
| Medications | Every few hours, at set times or once a day, with a second reminder if a dose is not marked; in the last days it says how long is left |
| Gym | Routines, 1,034 exercises plus your own, rest timers, progress and weight suggestions; follow the workout from the lock screen |
| Mochi | Experience, levels, streak and clothes to unlock; colour, body, face and texture your way |
| Cycle | Optional and off by default; can be locked with a fingerprint or PIN |
| Widgets | Five, in the app's theme; tick tasks and doses without opening it; preview them in Settings before adding them |

## How to use it

1. Tap **+** and write it as you would say it, in Spanish: «Pagar la luz mañana 6 pm» ("Pay the power bill tomorrow 6 pm"). You see what it understood before saving.
2. When the reminder arrives, tap **Hecho** ("Done") or snooze it from the notification.
3. Check **Hoy** ("Today") to see what is next.
4. Add a widget to the home screen.
5. Make a backup in **Ajustes → Datos** ("Settings → Data"); it can have a password.

## Architecture

![Mochi architecture](docs/img/arquitectura.en.svg)

Screens always go through repositories. The rules are pure functions. The only way out to the internet is "Task with Mochi", which is optional: it needs an invite code and sends only what is typed there. The AI provider may keep that text; the app says so.

<details><summary>A reminder, with the app closed</summary>

![Reminder sequence](docs/img/recordatorio.en.svg)
</details>

<details><summary>"Task with Mochi"</summary>

![Task with Mochi sequence](docs/img/tarea-con-mochi.en.svg)
</details>

## Technical challenges

- **Reminders with the app closed.** The answer goes into a queue saved on the phone before it is handled, so it survives if the process dies.
- **Sensitive data.** Encrypted database with the key in secure storage; backups use AES-256-GCM.
- **AI without a key in the app.** A FastAPI server holds it and allows 20 requests a day per install.
- **Migrations.** The database is on version 37; every change ships with a migration and a test.
- **Tests.** 6,315 for the app in the integration of 28 December 2026, plus 115 for the widgets in Kotlin.

## Built with

Flutter, Dart, Riverpod, Drift, SQLite3MultipleCiphers, Kotlin, Python, FastAPI and PostgreSQL.

## Status

In development, version 1.18.0 for Android. Not on Google Play yet. Sync, the full tablet layout and iOS are still to come.

---

Diagrams made with [archify](https://github.com/tt-a1i/archify). Typeface: [Outfit](docs/fonts/OFL.txt) (OFL).
