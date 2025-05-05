# Database Schema

## Purpose:
Poli-SEE’s Firestore database is structured around key collections like `users`, `candidates`, `ratings`, and `wtaufeedback`. Each collection stores structured, role-specific data—for example, user roles and login activity, candidate profiles, app feedback scores, and article usefulness ratings. This setup supports real-time updates, scalable queries, and secure role-based access.


## Database Diagram:
![image](https://github.com/user-attachments/assets/552ae155-b935-4298-b381-21f119431bb2)

## Collections and Documents:
Description of each collection and the structure of its documents. 
- Users: Information that is saved about users who chose to make an account.
  - `created_time:` When the user made an account (date)
  - `email`: Their email address (string)
  - `is_admin:` whether they have access to the admin research and candidate creation pages, along with edit and delete privileges. (bool)
  - `login_count:` Determines when to have NPS survey appear. (int)
  - `uid`: (string)
- Candidates: Information that appears on the page of candidates.
  - Citation: Footnote containing all of the citations for the page. (string)
  - CityTown: The city or town from which the candidate is from. (string)
  - County: The county from which the candidate is from. (string)
  - District: Number of the district of which the candidate represents. (int)
  - FirstName: Candidate's first name. (string)
  - Image: url path to an image of the candidate (image path)
  - LastName: Candidate's last name (string)
  - MiddleInitial: Candidate's middle initial (string)
  - Party: Candidate's political party (string)
- Ratings
  - customer_service: the score out of 5 that the user rates the app on an in-app survey (int)
  - nps_score: The score that the user gives in response to their NPS survey (int)
- wtaufeedback: Keeps track of which articles are rated useful by users.
  - candidateName: The last name of the candidate whose article has been rated by the user. (string)
  - like: Whether they rated the article useful or not. (bool)

JSON Schema:
305Soft standard JSON schema