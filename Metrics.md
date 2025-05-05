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

Customer Satisfaction (CSAT) Ratings

How It’s Measured:

- NPS: Triggered on the third login via a frontend pop-up; response logged to Firestore and tracked in Firebase Analytics via a custom event.

- App Ratings & Reviews: Monitored through Google Play and iOS App Store dashboards.

- CSAT: Optional in-app surveys asking users to rate their experience from 1 to 5; stored via Firestore or third-party survey tools.

## Engagement

## Adoption

## Retention

## Task Success