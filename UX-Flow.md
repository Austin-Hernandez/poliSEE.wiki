# UX Flow

## Purpose:
The UX Flow section outlines how users interact with Poli-SEE, providing developers with a clear sequence of user actions, screen transitions, and system responses. It ensures a smooth, intuitive experience by mapping out the user journey—from discovering local candidates to exploring their policy positions. This section helps developers build consistent and user-friendly interfaces by detailing expected behaviors and navigation logic. It also bridges the gap between design and development, aligning the app’s technical implementation with its intended user experience.


## Wireframes
<img width="911" alt="Screenshot 2025-04-25 at 9 10 11 AM" src="https://github.com/user-attachments/assets/4689fe66-581d-42eb-a3a9-2be92bf8bca1" />

## App Screen Flow
Flowchart Description: Regular User:

The app screen flow visualizes the navigation between screens in response to user interactions, specifically focusing on managing candidates, user accounts, and favorites. The flowchart shows the sequence of user steps as they move through the app, including key transitions, actions, and decision points.

---

## **Regular User**

**Starting Point:**  
User **signs up** or **logs in** through the **Sign-Up** or **Login** screens.

**Main Flow for Regular Users:**  
After successfully logging in or signing up:
- The user is directed to the **Search Page**, where they can search for political candidates.
- From the **Search Page**, the user can:
  - View candidate profiles (basic information such as name, age, hometown, and political party).
  - Navigate to the **Favorite Candidates** screen, where they can view and manage their list of favorited profiles.
  - Favorite or unfavorite candidates directly from profile views.

**Key Interactions for Regular Users:**
- Regular users **cannot edit, update, or delete** any candidate profiles.
- They **only have read and favorite/unfavorite capabilities**.
- After interactions, they may be directed to fill out an **NPS (Net Promoter Score)** survey to provide feedback on their experience.
- After submitting feedback, users are returned to the **Search Page**.

---

## **Admin User**

**Starting Point:**  
Admin users also **sign up** or **log in** through the same **Sign-Up** or **Login** screens.

**Main Flow for Admin Users:**  
After logging in:
- Admins are directed to the **Search Page**, like regular users.
- In addition to searching and favoriting candidates, admin users have access to:
  - An **Admin Candidate** screen for any selected profile, where they can:
    - **Update** existing candidate information.
    - **Delete** candidate profiles.
  - An **Administration** page where they can:
    - Search and manage all candidates.
    - Add **News Articles** to candidate profiles.
    - Write and save **Summaries**.
    - Navigate to the **New Candidate** screen to **create and add new candidates** to the database.

**Key Interactions for Admin Users:**
- Admins have full **CRUD (Create, Read, Update, Delete)** access to candidate profiles.
- After certain actions (like creating a new candidate or editing profiles), they may also be prompted with the **NPS feedback survey**.
- After submitting feedback, admins are returned to the **Search Page**.

---
![IMG_1776C5A65D8F-1](https://github.com/user-attachments/assets/f7b0c934-1324-489a-be5a-973633dae79a)


