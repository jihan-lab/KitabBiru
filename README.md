# KitabBiru

![React Native](https://img.shields.io/badge/React_Native-0.70-61DAFB?logo=react&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-Auth_·_Realtime_DB-FFCA28?logo=firebase&logoColor=black)

A mobile e-learning app built with **React Native** and **Firebase**. Learners create an account, set up a profile, browse learning modules and materials, and contact mentors.

Companion landing page: [Web-KitabBiru](https://github.com/jihan-lab/Web-KitabBiru).

## Status

This is a **prototype** built in November 2022.

| Area                                        | State                                                                  |
| ------------------------------------------- | ---------------------------------------------------------------------- |
| Register / login (Firebase Auth)            | ✅ Working                                                             |
| User profile, edit profile, photo upload    | ✅ Working, stored in Firebase Realtime Database                       |
| Home, module list, materials, mentor profile | 🎨 UI implemented with local dummy data                                |
| Messages / chat with mentors                | 🎨 UI implemented with dummy data, not yet connected to a backend      |
| Quiz                                        | 🚧 Placeholder screen                                                  |

## Tech stack

- React Native 0.70, React Navigation (stack + bottom tabs)
- Firebase Auth and Realtime Database
- `react-native-image-picker`, AsyncStorage, `react-native-flash-message`, `react-native-svg`

## Project structure

```
src/
├── components/   reusable UI (atomic design: atoms / molecules)
├── pages/        Splash, Login, Register, UploadPhoto, Home, ListModule, Module, Materi,
│                 Quiz, Messages, Chatting, MentorProfile, UserProfile, UpdateProfile
├── Router/       navigation
├── config/       Firebase initialisation
└── utils/        colors, fonts, form + storage helpers
```

## Getting started

Requires the [React Native development environment](https://reactnative.dev/docs/environment-setup).

```bash
yarn install
cd ios && pod install && cd ..   # iOS only
yarn android                     # or: yarn ios
```

## Next steps

- Store modules, materials and quizzes in the database instead of dummy data
- Real-time mentor chat (the same Firebase Realtime Database pattern I used in [MyDoctor](https://github.com/jihan-lab/MyDoctor))
- Quiz scoring and progress tracking per learner
