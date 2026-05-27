# Frontend Build Documentation

This page explains how to get the project running.

## What you need installed

- Node.js (LTS recommended)
- npm
- Expo CLI 
- Xcode if you want to run on iOS
- Android Studio and the Android SDK if you want to run on Android

## Clone the project

```bash
git clone git@github.com:amosproj/amos2026ss03-ailixir-intelligence.git
cd frontend/ailixir
```

If you already have the workspace open, just make sure your terminal is inside `frontend/ailixir`.

## Install dependencies

```bash
npm install
```

This installs the JavaScript dependencies needed for Expo, Tamagui, Firebase, and the app screens under `src/app/`.

## Start the app locally

```bash
npx expo start -c
```

You can also use the package script:

```bash
npm run start
```

Use the Expo developer tools to open the app on a simulator, emulator, or physical device.

- [Android emulator](https://docs.expo.dev/workflow/android-studio-emulator/)
- [iOS simulator](https://docs.expo.dev/workflow/ios-simulator/)

## Build and verify the code

Before sharing changes, run the checks the repository expects:

```bash
npx tsc --noEmit
npm run lint
```

For platform targets, use:

```bash
npm run web
npm run ios
npm run android
```

## Learn more

To learn more about developing your project with Expo, look at the following resources:

- [Expo documentation](https://docs.expo.dev/): Learn fundamentals, or go into advanced topics with our [guides](https://docs.expo.dev/guides).
- [Learn Expo tutorial](https://docs.expo.dev/tutorial/introduction/): Follow a step-by-step tutorial where you'll create a project that runs on Android, iOS, and the web.
