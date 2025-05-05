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
Poli-See uses Firebase Analytics to collect app usage data and track key user interactions automatically and manually, enabling informed product decisions and continuous improvement.

### Firebase Analytics Integration
Firebase Analytics is integrated directly through FlutterFlow, allowing automatic tracking of standard user behaviors such as screen views, session durations, and engagement metrics without requiring additional code.

### Custom Event Tracking
In addition to automatic tracking, Poli-See tracks custom metrics that are critical to product strategy:

- WTAU (Where They Align Usage): A custom event is triggered when users interact with features that compare candidate positions with their own values. This data is stored in Firestore to analyze usage trends and evaluate the value of the issue alignment feature.

- NPS (Net Promoter Score): After a user signs in for the third time, a custom NPS survey event is triggered via frontend logic. This survey pop-up collects user sentiment data, which is then written to Firestore for analysis and tracking over time.

### Authentication Context
User interactions tracked via Firebase Analytics are automatically associated with their Firebase Authentication ID (if logged in), enabling anonymized yet personalized data collection for metrics.

### Remote Configuration
Poli-See uses Firebase Remote Config to dynamically adjust app behavior and feature exposure without requiring an app update.

### FlutterFlow + Firebase Integration
FlutterFlow provides built-in support for Firebase Remote Config, allowing configuration values to be defined in Firebase and accessed from within the app interface. Common use cases include:

- Enabling or disabling the NPS survey pop-up logic.

- Controlling feature rollout for tools like WTAU (Where They Align).

- Adjusting UI text or toggling elements (e.g., showing an announcement bar or update message).

### Targeted Experiences
Remote Config can be combined with user segmentation and Firebase Analytics audiences to tailor experiences — such as showing different onboarding flows to new users or triggering experiments for specific regions or user behaviors.

###  A/B Testing Support
Remote Config values are used alongside Firebase A/B Testing to test changes in UI, feature timing (e.g., when the NPS appears), or feature visibility, providing data-driven validation of user experience changes.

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
