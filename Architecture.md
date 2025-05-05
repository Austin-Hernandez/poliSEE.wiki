# Architecture

## Purpose
The architecture of Poli-SEE consists of a Flutter-based frontend and a Firebase-backed serverless backend. The frontend is developed using Flutter and Dart via Flutterflow, structured as a multi-page application. Key interface components include authentication screens, a user-facing article favoriting system, and an admin panel with enhanced functionality. Admin users can interact with integrated third-party APIs (GNews and Gemini) to search for political news articles and generate AI-powered summaries, all from within the UI. The backend utilizes Firebase services, with Firestore handling persistent data storage for users and politician-related articles. Firebase Authentication manages user sign-in and role-based access, differentiating between regular users and admins. Admins are granted CRUD permissions for managing article content stored in Firestore. The GNews API is used to query news articles, while the Gemini API generates summaries from article URLs. These external services are accessed at runtime and do not store data within Firebase. This client-centric, serverless architecture supports real-time data syncing, role-specific functionality, and scalable integration with AI services.


## Architecture Diagram
<img width="1001" alt="Screenshot 2025-05-04 at 9 46 00 PM" src="https://github.com/user-attachments/assets/046b4ca5-5927-49c6-82a5-7c5c0d8ad0a8" />


## Frontend Architecture
Overview of the frontend structure, major components, and libraries used.
- Built using FlutterFlow (describe what that is)
Major components
- Widgets
   - Button
   - TextField
   - List View
Screens
- Login / Signup
- Search
- Candidate
- Admin Research
- Candidate Creation

## Backend Architecture
Overview of the backend structure, including the server, database, and third-party services.
- Authentication Service
- Firestore Database
- Firebase Analytics