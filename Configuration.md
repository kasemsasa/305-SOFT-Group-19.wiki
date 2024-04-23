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

### Firebase Configuration
1. Create a new Firebase project.
2. Set up Firebase Authentication.
3. Locate API key and database URL in settings of project.

**Here**
```javascript
// Firebase Configuration
const firebaseConfig = {
  **apiKey: "AIzaSyCBeXE8a5u3NHhqjb8O2ZvlVEMvrIkS5ko",**
  authDomain: "soft-group-19.firebaseapp.com",
  **databaseURL: "https://soft-group-19-default-rtdb.firebaseio.com",**
  projectId: "soft-group-19",
  storageBucket: "soft-group-19.appspot.com",
  messagingSenderId: "665883261095",
  appId: "1:665883261095:web:8e4434bd815e1feef64382",
  measurementId: "G-V2G64M9FGN"
};
```

### Thunkable Configuration
1. Create a new project in Thunkable.     
<br>![new project](https://github.com/kasemsasa/305-SOFT-Group-19/blob/5c38193a80d5b8861c835ff973938dfae9d8292d/docs/assets/images/Create-New)<br>
2. Import the Rhody Radar project files.
3. Configure the app settings, including API keys and permissions.     
<br>![firebase settings](https://github.com/kasemsasa/305-SOFT-Group-19/blob/a465d135ce49f835486c5254c2055b6abf98fcfe/docs/assets/images/firebase-settings.png)<br>

---

## Usage
- Open the Rhody Radar App on your device.
- Log in with your credentials.
- Explore the upcoming events, clubs, and following page.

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