# Meeting Notes

## SEPT 22, 2024
**Attendance:** All  
**Absent:** None  
**Note taker:** Jonah

### Notes:
- **Tech Stack:**  
  - React (Frontend)  
  - Typescript (Backend)  
  - MySQL (Database)  
  - Docker (Container)  
  - Python (Data Scraping)
- Discussed action items
- Created all user story first drafts
- Finalized user story 1

### Action Items:
- To Do:  
  - Code Management  
  - Architecture Diagram  
  - User Story Points Ranking  
  - Risk Management  
  - Sprint Plan  
  - Setup Github/Code Environment  
  - Gather Class Data  

---

## SEPT 23, 2024
**Attendance:** Xavier, Dimitri  
**Absent:** Vraj, Hassan, Carter, Jonah  
**Note taker:** Aly

### Notes:
- Discussed and finalized user stories 2-5

### Action Items:
- Continue finalizing user stories

---

## SEPT 26, 2024
**Attendance:** Vraj, Hassan, Carter, Jonah  
**Absent:** Xavier  
**Note taker:** Aly

### Notes:
- Discussed and finalized user stories 1-8
- Finished but not finalized user stories 9-14

### Action Items:
- Finalize the remaining user stories

---

## SEPT 29, 2024
**Attendance:** Xavier, Vraj, Hassan, Carter, Jonah  
**Absent:** None  
**Note taker:** Shivam

### Notes:
- Discussed and finalized user stories 9-14
- Completed iteration 1 documentation

### Action Items:
- Finish the GitHub wiki and initialize starting code

---

## OCT 6, 2024
**Attendance:** Aly, Vraj, Hassan, JC, Dimitri, Shivam, Xavier 
**Absent:** 
**Note taker:** Hassan

### Notes:
- Completed domain model
- Completed ER diagram

### Action Items:
- Finish component diagram, class diagram, GitHub wiki 

---

## OCT 27, 2024 
**Attendance:** Hassan, JC, Shivam, Xavier, Carter, Kaothar, Jonah, Vraj 
**Absent:** 
**Note taker:** Carter, Hassan

### Notes:
- Discussed figma mockup progress as well as front-end prototypes being developed. 
- Course prerequisites being met should be colour-coded instead of arrows
- Multiple prototype changes discussed
- Nav bar options discussed
- tasks organized per person
- completed sql initialization
- completed sql database
- discussed when and how to use docker to containerize 

### Action Items:
- Made goals for this sprint; register and login should be functional, create / edit timeline should be functional. Manually add all soen program for demo, not hooked up to backend, complete docker containerization

---

## Oct 29, 2024
**Attendance:** Xavier, JC, Jonah  
**Absent:**  
**Note Taker:** Xavier  

### Notes:
- discussed UI elements and what information will be shown in the course list page
- worked on drag and drop feature for the timeline page

### Action Items:
- Continue working on assigned tasks

---

## Nov 3, 2024
**Attendance:** JC, Kaothar, Carter, Dimitri, Vraj, Xavier  
**Absent:**  
**Note Taker:** Xavier  

### Notes:
- divided up work for the end of release 1
- discussed testing and user logging

### Action Items:
- assigned tasks for testing, presentation preperation, CI, docker container, mockups, diagrams and archetecture, as well as continuously filling out the README and wiki

---

## Nov 6, 2024
**Attendance:** JC, Kaothar, Carter, Dimitri, Xavier, Hassan, Shivam, Jonah, Gulnoor  
**Absent:**  
**Note Taker:** JC  

### Notes:
- discussed progress on Figma mockups, CI pipeline, front-end testing and back-end API. 
- Did a run through of the requirements checklist.
- Discussed updating wiki documentation. 
- Assigned more tasks and organized future meetings.
- Diagnosed issues with docker
- Completed signup/login routes

### Action Items:
- Merged some PRs related to course data update, CI pipeline integration, front-end dev, front-end testing and backend API dev. 

## Nov 17, 2024
**Attendance:** Hassan, Jonah, Kaothar
**Absent:** 
**Note taker:** Jonah

### Notes:
- Discussed backend/frontend integration.
- Specified APIs required by frontend.
- Discussed next user story to implement.

### Action Items: Create routes, mockups, integrate authentication routes, cleanup branches.

---
## DEC 17, 2024
**Attendance:** Hassan, Jonah, Carter, Vraj, Kaothar, Xavier, Shivam, Pai
**Absent:** 
**Note taker:** Hassan

### Notes:
- Recap entire project for newcomer. 
- Assigned redesign tasks for login, signup, user account
- Discussed database changed

### Action Items:
- Recreate new ER diagram
- Match frontend style to figma
---
## DEC 23, 2024
**Attendance:** Hassan, Shivam, Pai, Aly
**Absent:** None
**Note taker:** Aly
### Notes

**1. Database Schema Review:**

*   **ER Diagram Revision:** Reviewed and revised the Entity-Relationship Diagram.
    *   **User Table Attributes:** Added the following attributes to the `user` table:
        *   `firstName`
        *   `lastName`
        *   `email`
        *   `password`
    *   **`coursePool` Table Removal:** Decided to remove the `coursePool` table and replace all references to it with the `name` attribute of the relevant entity.
    *   **`courseXcoursePool` Table Renaming:** Decided to rename the `courseXcoursePool` table to `CoursePool`.

**2. Backend Development Tasks:**

*   Identified the following key backend tasks:
    *   Reworking the database structure.
    *   Exposing CRUD (Create, Read, Update, Delete) operations through APIs.
    *   Implementing proper testing for API endpoints.
    *   Implementing password hashing for security.
    *   Adding database indexing for performance optimization.

**3. GitHub Conventions:**
*   The following guidelines were discussed to address the poor grade we took for trivial issues and commit logs
*   For guidelines on managing issues, see our [Issue Tracking Conventions](https://github.com/DobDub/TrackMyDegree/wiki/Code-Management#effective-issue-management).
*   For our branching and Pull Request strategy, refer to the [Branching and Pull Request Conventions](https://github.com/DobDub/TrackMyDegree/wiki/Code-Management#branching-and-pull-request-strategy).
*   For details on commit message formatting and changelog generation, see the [Commit Message and Changelog Conventions](https://github.com/DobDub/TrackMyDegree/wiki/Code-Management#commit-message-and-changelog-conventions).

**Action Items:**

| Task                                 | Description                                                                                                                                                               | Assignee     |
| :----------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :----------- |
| Database Structure Modification       | Implement the discussed changes to the database schema, including removing the `coursePool` table, renaming `courseXcoursePool` to `CoursePool`, and adjusting related relationships. | @Aly-Hussein |
| Migrate Testing to Docker Container | Create a dedicated Docker container for running tests, ensuring isolation and reproducibility. Configure CI/CD to use this container for automated testing.                    | @Dobub |
| Database Documentation  | Write down a brief description of tables in the DB just in case anyone forgets the purpose of one of the tables   | @Aly-Hussein |
| Expose CRUD Operations via APIs     | Implement API endpoints to expose CRUD (Create, Read, Update, Delete) operations for all relevant database tables, ensuring proper input validation and error handling.      | @Shiv2205 @Pai  |