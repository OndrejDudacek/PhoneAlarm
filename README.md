# PhoneAlarm

PhoneAlarm is a small mobile alarm app that can detect movement and respond with a sound and, when supported, the device's flashlight. It is built with Vue and Capacitor to bring a web-based interface together with native device features.

> **Course project:** This application was created as a school project for an assignment to build a functional native application using Vue and either Capacitor or Electron. The project explores Capacitor plugins and communication with mobile-device features; it is an educational prototype, not a production-ready security or safety system.

## What it does

- Arm or disarm the motion alarm from the app.
- Listen for device movement while the alarm is armed.
- When movement is detected, play a looping alarm sound and toggle the flashlight if the device supports it.
- Keep the device awake while the alarm is triggered, when supported.

Plugin and hardware support can vary between devices and platforms. The app needs the relevant device permissions, and it should not be relied on as a security, emergency, or safety alarm.

## Built with

- [Vue 3](https://vuejs.org/) and [TypeScript](https://www.typescriptlang.org/)
- [Vite](https://vite.dev/)
- [Capacitor](https://capacitorjs.com/)
- Capacitor Motion, Native Audio, Flash, and Keep Awake plugins

## Getting started

### Requirements

- Node.js `^20.19.0` or `>=22.12.0`
- npm
- Android Studio for Android builds, or Xcode on macOS for iOS builds

### Install and run the web development server

```sh
npm install
npm run dev
```

The web development server is useful for working on the interface. Native device plugins require a native build and may not work in a regular desktop browser.

### Build and sync native projects

```sh
npm run build
```

This type-checks and builds the web app, then syncs the output with the Capacitor native projects. To open a project in its native IDE:

```sh
npx cap open android
npx cap open ios
```

Build and run the app on a device or emulator from Android Studio or Xcode. Native platform setup and signing may be required.

## Project structure

- `src/` — Vue application
- `public/alarm.mp3` — alarm sound
- `android/` — Android native project
- `ios/` — iOS native project

## License

No license has been added to this repository. Public visibility alone does not grant permission to reuse, modify, or distribute the code.
