# TourFlow

![React Native](https://img.shields.io/badge/React_Native-0.71-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=for-the-badge&logo=firebase&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Built in 2023](https://img.shields.io/badge/built_in-2023-lightgrey?style=for-the-badge)

![TourFlow logo](https://user-images.githubusercontent.com/86223874/227619170-9aa02b5d-4769-4ca5-99d5-62d7377c145d.png)

A mobile guide for people travelling in Sri Lanka. It brings places to visit, restaurants, transport companies and tour guides together in one app.

*SLIIT group project, 2023. This is a fork of the [team repository](https://github.com/IshanNadeera/TourFlow).*

## Features

| Area | What it offers |
|---|---|
| **Locations** | Attractions with a photo, city, district and description |
| **Restaurants** | Places to eat with city, opening hours and description, plus a help page |
| **Transport** | Transport companies with contact details and the area they cover |
| **Guides** | Tour guides with phone number, age, language, city and district |
| **Accounts** | Email and password sign-up and sign-in |

Each area supports adding, viewing, editing and deleting entries. Locations, restaurants and guides can also be searched. The add buttons are shown only to admin accounts.

## Tech stack

- **App:** React Native 0.71, React 18, React Navigation (stack and bottom tabs)
- **Backend:** Firebase Authentication and Cloud Firestore
- **UI:** Lottie animations, image picker, alert dialogs

## Project structure

```
TourFlow/
├── App.js              Navigation stack
├── android/  ios/      Native projects
├── img/                Images and Lottie animations
└── src/
    ├── navigation/     Bottom tabs
    ├── screens/        Login, Register, Splash, and one folder per area
    └── utils/          Shared colours
```

## Getting started

You need Node.js 18 and the [React Native Android environment](https://reactnative.dev/docs/environment-setup).

1. Create a Firebase project, then turn on **Email/Password** sign-in and **Cloud Firestore**.
2. Register an Android app with the package name `com.tourflow`, and replace `TourFlow/android/app/google-services.json` with your own file.
3. Install and run:

   ```bash
   cd TourFlow
   npm install
   npm run android
   ```

New accounts get the `user` role. To make an admin, change `role` to `admin` on that person's document in the `users` collection.

**Before real use:** the app hides only the add buttons by role; editing and deleting are open to every signed-in user. This repository does not include Firestore security rules, so add rules that check the role on the server. The iOS project has no Firebase configuration, so only Android is covered here.

## Firestore collections

| Collection | Contents |
|---|---|
| `users` | Name, email and role |
| `Locations` | Attractions |
| `Restaurants` | Restaurants |
| `Company` | Transport companies |
| `Guides` | Tour guides |

## Team

Main areas, based on the commit history:

| Member | Main area |
|---|---|
| Ishan Nadeera (leader) | App setup, sign-in, registration and locations |
| Pulasthi Tharaka | Transport companies |
| Hirosh Koshila | Tour guides |
| Dimagi Perera | Restaurants |
