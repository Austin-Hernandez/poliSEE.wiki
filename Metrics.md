# Metrics Description - HEART Framework:
[HEART Framework.pdf](https://github.com/user-attachments/files/19930685/HEART.Framework.pdf)

## Metrics Collection:
(formerly METRICS.md)

The **HEART Framework**, developed by Google, helps measure user experience across five categories: **Happiness, Engagement, Adoption, Retention,** and Task Success. Poli-See leverages a mix of automatic Firebase Analytics tracking, custom event logging, and direct feedback channels to monitor user behavior and continuously optimize the product.

## Happiness
Definition: Measures user satisfaction and perception of value.

Key Metrics:
- Net Promoter Score (NPS)
- App Store Ratings
- App Store Reviews
- Customer Satisfaction (CSAT) Ratings

How It’s Measured:
- NPS: Triggered on the third login via a frontend pop-up; response logged to Firestore and tracked in Firebase Analytics via a custom event.
- App Ratings & Reviews: Monitored through Google Play and iOS App Store dashboards.
- CSAT: Optional in-app surveys asking users to rate their experience from 1 to 5; stored via Firestore or third-party survey tools.

## Engagement
Definition: Measures how frequently and meaningfully users interact with Poli-See.

Key Metrics:

- Daily Active Users (DAU)
- Number of Searches
- Search Feature Usage Rate
- Time on App / Average Session Length
- Click-Through Rate (CTR) from Search to Candidate
- Notification Click-Through Rate

How It’s Measured:

- DAU: Automatically tracked via Firebase Analytics.
- Session Length: Measured through Firebase’s engagement metrics.
- Search Events & CTR: Captured via custom Firebase events, especially for tracking "Search > Candidate" flow.
- Notifications: Click-throughs measured via Firebase Cloud Messaging (FCM) analytics or integrated third-party tools.

## Adoption
Definition: Measures how many new users start using the app or key features.

Key Metrics:

- App Downloads
- Account Creations
- App Launches
- Registration Rate

How It’s Measured:

- Downloads: Tracked via Google Play Console and App Store Connect.
- Registrations: Tracked through Firebase Authentication.
- App Launches & Registrations: Tracked via Firebase Analytics and custom events.
- Registration Rate: Calculated as the ratio of completed signups to registration page views.

## Retention
Definition: Measures how often users return and rely on Poli-See as a trusted tool.

Key Metrics:

- Return Rate (Day 1, Day 7, Day 30)
- Starred (Favorited) Candidates
- Log-in Rate
- Notification Opt-in Rate
- Return Visits to Candidate Profiles
- Churn Rate

How It’s Measured:

- Retention Rates: Provided by Firebase Analytics cohort reports.
- Favoriting: Logged via custom Firestore events when users save candidates.
- Logins: Tracked via Firebase Authentication.
- Candidate Re-visits: Measured by custom events tied to specific user IDs and content views.
- Churn: Calculated by analyzing periods of inactivity per user ID.

## Task Success
Definition: Measures how efficiently users complete key tasks and achieve their goals.

Key Metrics:

- Search Success Rate
- WTAU (Where They Align) Interactions
- WTAU Positive Feedback Rate
- Article Usefulness (e.g., "Was this useful?")
- Click-to-Read Ratio (Search vs. Article Click)
- Goal Completion Rate (e.g., saving a candidate)

How It’s Measured:

- WTAU Events: Custom events log alignment, interactions, and sentiment outcomes in Firestore.
- Search-to-Click Metrics: Calculated by comparing users who search to those who click through to candidates or articles.
- Usefulness Feedback: Collected via in-app surveys or rating prompts.
- Goal Completion: Custom Firebase Analytics events triggered on successful task flows (e.g., saving a candidate, viewing multiple profiles).