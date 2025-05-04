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