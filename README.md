# Patients Android Application

A native Android app for a small clinic front desk, built in Kotlin. It lets a
receptionist/user register an account, log a patient in, select the
treatments a patient received, calculates the total cost, and review a
running report of all patients treated.

## Features

- **Account registration** — create an account with full name, username,
  email, and password (password must be at least 6 characters); credentials
  are stored locally on the device.
- **Login** — authenticate with the registered username and password.
- **Patient dashboard** — after login, shows the account holder's name with a
  menu to create a **New Patient** entry, view the **Report**, **Logout**, or
  **Exit** the app.
- **Treatment selection & cost calculator** — choose one or more treatment
  types for a patient (Medical Treatment: $50, X-Ray: $20, Medical Analysis:
  $70); the app totals the cost and saves the patient record.
- **Account management** — a context menu on the account name allows
  **updating** the account details (full name, username, email) or
  **deleting** the account (with a confirmation dialog), which logs the user
  out.
- **Patient report** — a scrollable list (RecyclerView) of all saved patient
  records, showing patient name, treatments received, and cost, pulled from
  the local database.

## Tech Stack

- **Language:** Kotlin
- **Min SDK:** 15 &nbsp;•&nbsp; **Target/Compile SDK:** 29
- **Build tools:** Gradle 5.6.4, Android Gradle Plugin 3.6.3
- **UI:** AndroidX AppCompat, ConstraintLayout, Material Components,
  RecyclerView
- **Data storage:**
  - `SharedPreferences` for the user account (registration/login/profile
    fields)
  - A local SQLite database (`clinic.db`, managed via `SQLiteOpenHelper`)
    storing patient records — name, treatments, and cost
- No remote backend, REST API, or Firebase is used — all data is stored
  on-device.

## How to Build & Run

1. Clone or download this repository.
2. The project sources are packaged as `Patient App.rar` at the repository
   root — extract it to get the standard Android project folder (containing
   `app/`, `build.gradle`, `gradle/`, etc.).
3. Open the extracted `Patient App` folder in **Android Studio**.
4. Let Gradle sync (the project uses Gradle 5.6.4 / AGP 3.6.3, so an older
   Android Studio version, or allowing Studio to manage/upgrade the wrapper,
   is recommended for a smooth sync).
5. Run the app on an emulator or physical device with Android 4.0.3
   (API 15) or higher.
6. On first launch, register a new account, then log in with the same
   credentials to reach the patient dashboard.

No external configuration files (e.g. API keys, Firebase config) are
required — the app works fully offline.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE)
file for details.

## Author

Qusai AlHaj Hasan — [GitHub](https://github.com/QusaiAlHajHasan-IoT)
