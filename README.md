# HabitSetu — Habit Tracker App

A personal Android application to build and maintain daily habits. Track streaks, visualise progress through a monthly activity heatmap, and stay consistent with daily reminders.

> Currently available on **Google Play Store** under closed testing.

---

## Screenshots

### Light Theme

| Home | Add Habit | Stats   |
|------|-----------|---------|
| ![Home Light](screenshots/light/home.jpg) | ![Add Habit Light](screenshots/light/add_habit.jpg) | ![Stats Light](screenshots/light/stats.jpg)

### Dark Theme

| Home | Add Habit |  Stats  |
|------|-----------|---------|
| ![Home Dark](screenshots/dark/home.jpg) | ![Add Habit Dark](screenshots/dark/add_habit.jpg) | ![Stats Dark](screenshots/dark/stats.jpg) |


---

## Features

- **Habit tracking** - Create and manage daily habits with a simple, clean interface
- **Streak tracking** - Monitor current streak, best streak, and total completions per habit
- **Monthly activity heatmap** - Visualise daily habit completion in a GitHub-style contribution graph
- **Statistics view** - Review overall progress and completion history at a glance
- **Daily reminders** - Scheduled notifications to keep you consistent
- **Light & dark theme** - Full support for both system themes
- **Offline-first** - All data stored locally on device using Room DB, no internet required

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Kotlin |
| UI | Jetpack Compose |
| Architecture | Clean Architecture, MVVM |
| Local Database | Room DB |
| Async | Coroutines, Flow |
| Notifications | WorkManager |
| Navigation | Jetpack Navigation Component |
| Build | Gradle |

---

## Architecture

The app follows **Clean Architecture** with three layers:

```
app/
├── core/         # Reminder, Permission, Worker
├── data/         # Room DB, DAOs, repositories(implementation)
├── domain/       # Models
└── ui/           # Jetpack Compose UI, ViewModels, NavGraph
```

---

## Getting Started

### Prerequisites

- Android Studio Narwhal or later
- Android SDK 29+
- AGP 8.11.2
- Gradle 8.14.3
- Kotlin 2.2.21

---

## Project Status

| Status | Detail |
|--------|--------|
| Development | Active |
| Play Store | Closed Testing |
| Min SDK | Android 10.0 (API 29) |

---

## License

© 2026 HabitSetu. All rights reserved.
This is a closed-source personal project.

---

## Contact

**Jay Thanki**
[LinkedIn](https://www.linkedin.com/in/jaythanki-ce/) · [GitHub](https://github.com/jaythanki18) · jaythanki.ce@gmail.com