# Rhody Radar App Backend Guide

## Table of Contents
1. [Introduction](#introduction)
2. [Backend Architecture](#backend-architecture)
3. [Data Structure](#data-structure)
4. [Global Metrics](#global-metrics)
5. [Data Ingestion](#data-ingestion)
6. [Security Rules](#security-rules)
7. [Contact](#contact)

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

## Data Ingestion
To ensure that the club and event information in the Rhody Radar App is up-to-date, we use a daily web scraper Python script run through GitHub Actions. This script scrapes data from campus club/org and event websites and stores it in our Firebase Realtime Database. The GitHub Actions workflow is scheduled to run daily, ensuring that our database is regularly updated with the latest information.

For more technical details about the web scraper script and GitHub Actions workflow, please refer to our [GitHub repository](https://github.com/kasemsasa/305-SOFT-Group-19).

---

## Security Rules
Firebase Realtime Database security rules are configured to ensure data integrity and protect user privacy. Only authenticated users can read or write data, and data validation rules are applied to maintain data consistency.

```json
{
  "rules": {
    ".read": "auth != null",
    ".write": "auth != null"
  }
}
