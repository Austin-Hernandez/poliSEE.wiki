# Backend Services

## Purpose:
This document outlines the configuration and usage of the backend services integrated into the Poli-See app. These services include Authentication, Database Security, Metrics/Analytics, and Remote Configuration. Each component is essential to ensuring a secure, personalized, and insightful experience for users as they navigate local political information.

## Authentication:
**Purpose:** Configures and manages the authentication system for the app, including the methods used for user authentication and any custom rules or integrations.

### Authentication Usage
- Authentication in Poli-See is used to verify user identities during login and to manage secure account creation for personalized features like saving favorite candidates.

### Authentication Methods
- **Email/Password:** Poli-See uses email and password-based authentication to allow users to create accounts, sign in, and access their personalized political insights securely.

### Custom Authentication Rules
- Poli-See relies on standard Firebase Authentication methods, with no additional custom authentication rules implemented at this time.

## Database Security:
How/where it is set: The database security rules are set by Flutterflow and Firebase.

**Rules:**

-Write/read access.

-Delete/create access.

## Metrics/Analytics:
Describe how all metrics are collected referring to specific services on the backend (e.g. Firebase Analytics).
- Firebase Analytics Integration
- Data collection

- Purpose.
- Authentication.
- Cloud Functions.
- Database Security.
- Metrics/Analytics. 
- A/B Testing.
- Remote Configuration.

**Metric 1 – Registration Rate**
Measured using Google Analytics to track user sign-ups and onboarding flow completion.

**Metric 2 – Net Promoter Score (NPS)**
Collected through an in-app survey that prompts users after a set number of logins. Responses are logged as custom events in Google Analytics for analysis.

**Metric 3 – Daily Active Users (DAU)**
Tracked using Firebase Analytics' built-in "Active Users" metric, which records unique users engaging with the app each day.

**Metric 4 – Click-Through Rate (CTR)**
Custom events track user movement through Poli-See’s “Golden Path” — specifically from the Search page to Candidate profiles — to calculate the percentage of users who complete the intended flow.

**Metric 5 – Goal Completion Rate**
Custom events are configured to measure the completion of key in-app actions, such as saving a candidate or viewing multiple profiles.

**Metric 6 – Time Since Last Login**
Monitored in Firebase Analytics to understand user return patterns and inactivity gaps.
