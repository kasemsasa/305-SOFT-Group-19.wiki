# Rhody Radar App Backend Guide

## Table of Contents
1. [Introduction](#introduction)
2. [Backend Architecture](#backend-architecture)
3. [Data Structure](#data-structure)
4. [Global Metrics](#global-metrics)
5. [Security Rules](#security-rules)
6. [Contact](#contact)

---

## Introduction
This guide provides an overview of the backend architecture of the Rhody Radar App, which utilizes Firebase Realtime Database for storing club, event, and user data, as well as global metrics.

---

## Backend Architecture
The Rhody Radar App backend is built using Firebase Realtime Database, providing a scalable and flexible backend infrastructure. Firebase ensures seamless data synchronization across devices, making it easy to manage club, event, and user data.

---

## Data Structure
### Clubs
- club_id
- name
- description
- category
- image_url
- contact_email
- social_media_links

### Events
- event_id
- name
- description
- date
- time
- location
- club_id
- image_url

### Users
- user_id
- username
- email
- password (hashed)
- profile_picture_url
- following_clubs
- attended_events

---

## Global Metrics
The backend tracks the following global metrics to monitor app usage and performance:

- Total number of active users
- Number of new club registrations
- Number of new event registrations
- Most followed clubs
- Most attended events

---

## Security Rules
Firebase Realtime Database security rules are configured to ensure data integrity and protect user privacy. Only authenticated users can read or write data, and data validation rules are applied to maintain data consistency.

```json
{
  "rules": {
    ".read": "auth != null",
    ".write": "auth != null",
    "clubs": {
      "$club_id": {
        ".validate": "newData.hasChildren(['name', 'description', 'category'])"
      }
    },
    "events": {
      "$event_id": {
        ".validate": "newData.hasChildren(['name', 'description', 'date'])"
      }
    },
    "users": {
      "$user_id": {
        ".validate": "newData.hasChildren(['username', 'email'])"
      }
    }
  }
}
