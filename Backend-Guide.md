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
- id
- name
- description
- city
- state
- zip_code
- street1
- street2
- email
- image_url
- external_website
- instagram_url

### Events
- id
- image_url
- name
- organization_id
- start_time
- tags
- address
- address_name

### Users
- user_id
- email
- followed_clubs
- followed_events
- log_in_count
- preferences
- weekly_session_duration

---

## Global Metrics
The backend tracks the following global metrics to monitor app usage and performance:

- CTR (Click-Through Rate) Final
- CTR (Click-Through Rate) Start
- NPS (Net Promoter Score) Rating
- NPS (Net Promoter Score) Feedback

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
