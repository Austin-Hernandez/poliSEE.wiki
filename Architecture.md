# Architecture

## Purpose
The architecture of Poli-SEE consists of a Flutter-based frontend and a Firebase-backed serverless backend. The frontend is developed using Flutter and Dart via Flutterflow, structured as a multi-page application. Key interface components include authentication screens, a user-facing article favoriting system, and an admin panel with enhanced functionality. Admin users can interact with integrated third-party APIs (GNews and Gemini) to search for political news articles and generate AI-powered summaries, all from within the UI. The backend utilizes Firebase services, with Firestore handling persistent data storage for users and politician-related articles. Firebase Authentication manages user sign-in and role-based access, differentiating between regular users and admins. Admins are granted CRUD permissions for managing article content stored in Firestore. The GNews API is used to query news articles, while the Gemini API generates summaries from article URLs. These external services are accessed at runtime and do not store data within Firebase. This client-centric, serverless architecture supports real-time data syncing, role-specific functionality, and scalable integration with AI services.


## Architecture Diagram
<img width="1001" alt="Screenshot 2025-05-04 at 9 46 00 PM" src="https://github.com/user-attachments/assets/046b4ca5-5927-49c6-82a5-7c5c0d8ad0a8" />


## Frontend Architecture
The frontend of the Poli-See app is developed using FlutterFlow, a visual development platform that simplifies UI development through a drag-and-drop interface. The architecture is designed for modularity, scalability, and efficient collaboration between designers and developers.

*** Major Components
Widgets
Widgets serve as the reusable building blocks of the app’s interface. Poli-See relies on several key widget types:

- Button Widget – Powers interactions like logging in, saving candidates, and submitting admin forms.

- TextField Widget – Used for input fields in login/signup, search, and candidate creation forms.

- ListView Widget – Displays scrollable content such as search results, candidate profiles, or research items.

*** Screens
The app is organized into a series of core screens, each serving a specific function:

- Login / Signup Screen – Allows users to register or access their accounts.

- Search Screen – Enables users to find candidates by name or district.

- Candidate Screen – Displays detailed profiles, including issue positions and recent news.

- Admin Research Screen – A restricted-access interface for curating and managing article summaries or research content.

- Candidate Creation Screen – Lets the admin create and update candidate records in the database.

*** UI Design Workflow
All user interface designs begin in Figma, where the visual identity and user experience are mapped out. Once approved, these designs are recreated in FlutterFlow using widgets and logic connections, ensuring consistent functionality and user flow.

*** Tools & Technologies
FlutterFlow – The primary tool used for frontend development, offering a visual editor for screens, widgets, and logic flows.

Figma – Used for UI/UX design, prototyping, and review prior to implementation.

*** Interaction with Backend
The frontend communicates with Firebase services via API calls to handle user authentication and real-time data updates.

- Authentication – Managed through Firebase Authentication when users log in or register.

- Data Management – Firestore is used to store and retrieve data such as candidate details, saved favorites, and research content.

- Admin Features – The product owner, using an admin account, can create and edit candidate profiles through the frontend, with changes instantly reflected in the backend.

## Backend Architecture
Overview of the backend structure, including the server, database, and third-party services.
- Authentication Service
- Firestore Database
- Firebase Analytics