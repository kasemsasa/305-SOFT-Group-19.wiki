# Rhody Radar App Configuration Guide

## Table of Contents
1. [Introduction](#introduction)
2. [Prerequisites](#prerequisites)
3. [Installation](#installation)
4. [Configuration](#configuration)
5. [Usage](#usage)
6. [Troubleshooting](#troubleshooting)
7. [Contact](#contact)

---

## Introduction
This guide provides step-by-step instructions for configuring the Rhody Radar App on various platforms.

![Rhody Radar Logo](https://github.com/kasemsasa/305-SOFT-Group-19/blob/61ab3e17f3f7df98b2171ecf0c8a2ab2f59cfc26/docs/assets/images/rhody-radar-high-resolution-logo%20(2).png)

---

## Prerequisites
- Thunkable Pro Account
- Firebase Account
- Android Studio (for Android development)

---

## Installation
### Android
1. Download the APK file from Google Play or the official website.
2. Open the APK file and follow the installation instructions.

### Web
1. Visit the official Rhody Radar website.
2. Follow the on-screen instructions to install the web app.

---

## Configuration
### Thunkable Configuration
1. Create a new project in Thunkable.
2. Import the Rhody Radar project files.
3. Configure the app settings, including API keys and permissions.

### Firebase Configuration
1. Create a new Firebase project.
2. Set up Firebase Authentication, Firestore, and Firebase Cloud Messaging.
3. Update the Firebase configuration in the app code.

```javascript
// Firebase Configuration
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_AUTH_DOMAIN",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_STORAGE_BUCKET",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

---

## Usage
- Open the Rhody Radar App on your device.
- Log in with your credentials.
- Explore the dashboard, events, and clubs.

![Usage](images/usage.png)

---

## Troubleshooting
### App Crashes
- Ensure all permissions are granted.
- Check for updates to the app and system software.

### Firebase Errors
- Verify Firebase configuration settings.
- Check Firebase console for any error messages.

---

## Contact
For any inquiries or more information, please open an issue on this repository or contact us directly.

---