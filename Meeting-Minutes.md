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

### Action Items

| Task                                 | Description                                                                                                                                                               | Assignee     |
| :----------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :----------- |
| Database Structure Modification       | Implement the discussed changes to the database schema, including removing the `coursePool` table, renaming `courseXcoursePool` to `CoursePool`, and adjusting related relationships. | @Aly-Hussein |
| Migrate Testing to Docker Container | Create a dedicated Docker container for running tests, ensuring isolation and reproducibility. Configure CI/CD to use this container for automated testing.                    | @Dobub |
| Database Documentation  | Write down a brief description of tables in the DB just in case anyone forgets the purpose of one of the tables   | @Aly-Hussein |
| Expose CRUD Operations via APIs     | Implement API endpoints to expose CRUD (Create, Read, Update, Delete) operations for all relevant database tables, ensuring proper input validation and error handling.      | @Shiv2205 @Pai  |
---
## DEC 31, 2024
**Attendance:** Hassan, Aly, Jonah, Viraj, Xavier
**Note taker:** Aly

### Release 1 Grade Review

The team reviewed the feedback on Release 1 and identified several areas for improvement:

*   **Git Conventions:** We need to ensure better adherence to Git conventions, particularly regarding issue tracking, branching and pull request strategies, and commit message formatting. Refer to the following resources for details:
    *   Issue Tracking Conventions: [Effective Issue Management](https://github.com/DobDub/TrackMyDegree/wiki/Code-Management#effective-issue-management)
    *   Branching and Pull Request Conventions: [Branching and Pull Request Strategy](https://github.com/DobDub/TrackMyDegree/wiki/Code-Management#branching-and-pull-request-strategy)
    *   Commit Message and Changelog Conventions: [Commit Message and Changelog Conventions](https://github.com/DobDub/TrackMyDegree/wiki/Code-Management#commit-message-and-changelog-conventions)
*   **Deployment and Rollout:**
    *   **Rollout Plan:** A detailed rollout plan is critical. This should include:
        *   A phased deployment approach, starting with a beta version for a limited user group (50-70 students).
        *   Implementation of CI/CD pipelines for automated deployments.
        *   User feedback mechanisms (questionnaires) to gather feedback after each deployment phase.
    *   **Alpha Version:** We need to define the user stories that will be included in the alpha version to showcase functionality to Dr. Akgunduz.
    *   **User Story Completion:** Team members should actively track progress on assigned user stories by adding comments with screenshots. Emphasize the importance of clear and concise code comments, even for seemingly simple tasks.
    *   **Deployment Criteria:** Closing the first five issues in the project is a prerequisite for deployment.

### Action Items

| Task                                   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Assignee    |
| :------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------- |
| Add Demo and Slides to README         | add the demo and relevant PowerPoint slide content to the project README. (Make sure to include the important files section)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | @jcjc1233|
| Create User Persona Document           | create a user persona document.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | @Aly-Hussein |
| Implement Transcript Upload          | implement transcript upload functionality within the application. This includes reading the data from the admission letter to save the exemptions, deficiencies and the student degree as well as reading data from a transcript to automatically populate the timeline element with the previously taken courses                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | @Vraj2301      |
| Course Recommendation Feature        | The team will develop a feature that recommends course registration options to users.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Unassigned|
| Integrate Coop/Work Term Functionality | The team will integrate coop/work term functionality into the application timeline. populating the work term in the time line with the relevant course equivalent of coop                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Unassigned |
| Review Frontend Directory Structure    | The frontend team will review and potentially restructure the frontend directory structure for better logical separation of concerns.                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Unassigned |
| Add Logging Libraries to Backend      | The backend team will implement logging libraries to track system activity.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Unassigned |
| Implement Backend Testing             | The backend team will implement mocks and stubs for unit testing. They will also investigate failing tests and identify root causes.                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Unassigned |
| Re-enable Test Enforcement Action      | The team will re-enable the GitHub action that enforces passing tests before merging pull requests.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Unassigned       |
| Populate DB |  Populate the DB with the scraped data                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Unassigned         |
| Scrape New Degree Data               | The team will scrape new degree data from the undergraduate calendar.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Unassigned       |

---
## Jan 9, 2025

**Attendance:** Aly, Viraj, Hassan, Jonah, Kaothar, Xavier, JC, Carter, Gulnoor
**Note taker:** Aly

### Notes

The meeting focused on the following key areas:

*   **Git Conventions:** Discussion and clarification on branch naming conventions and the process for pushing changes to the `dev` branch.
*   **Pull Request Review:** Review of the Pull Request for the Timeline feature.
*   **Frontend API Requests:** Discussion of API requests needed by the frontend team and the immediate need to begin implementing these calls within the frontend application.
*   **Team Standup:** A team standup was conducted to review individual progress and current tasks.
*   **Figma Mockups:** Updates and progress on the Figma mockups were shared.

### Action Items

| Task                                   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Assignee    |
| :------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------- |
| Fetch Possible Deficiencies         | Contact the stakeholder Associate Dean Dr. Ali Akgundz to fetch a list of all possible deficiencies| @Aly-Hussein|
---
## Feb 9, 2025

**Attendance:** All
**Note taker:** JC

### Notes

This meetings is a quick recap of the work done in release 2:

*   **Git Conventions:** All commits should now be pushed to beta-release.
*   **Testing and CI/CD** Frontend and backend testing still needs a little work. CI/CD is mostly done by Hassan.
*   **Deployment** Deployment needs to be done ASAP so we can gather user feedbacks.
*   **Stakeholder** Stakeholders need to be contacted for feedback, for example advisors. 

### Action Items

| Task                                   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Assignee    |
| :------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------- |
| Deployment         | Deploy as soon as possible | @Vraj @Hassan @Jonah|
| Contact advisors         | Email them | @JC|

---
## Feb 27, 2025

**Attendance:** All except Aly
**Note taker:** Pai

### Notes

Emergency meeting after receving release 2 grades:

*   **Grade breakdown:** Lost a lot of mark because we don't have deployement figured out and we are receiving 0 feedback.
*   **Git Conventions:** Same as before, push all commits to Beta-release and merge into main on a weekly basis.
*   **Deployment:** Deployement is up, please spread the word and gather user feedback.
*   **Testing** Frontend and backend testing script has been worked on.
*   **Branch issue** Please delete your own branch after merging

### Action Items

| Task                                   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Assignee    |
| :------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------- |
| Spread the our website to concordia students         | make people sign up for our website | @All |

---
## Mar 8, 2025

**Attendance:** All except Aly
**Note taker:** Carter 

### Notes

This meeting focused on:

*   **Timeline page bug** Drag and drop is causing some issues, add a remove button for each course for now.
*   **Active users:** We are getting some active users now! The progress is slow but steady.
*   **Git Conventions** Please don't merge into main during the day, that will bring the deployment service down temporarily
*   **Branch issue** Again, please delete your own branch after merging

### Action Items

| Task                                   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Assignee    |
| :------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------- |
| keep spread the our website to concordia students         | make people sign up for our website | @All |
| timeline bug fix        | add the remove button | unassigned |

---
## Mar 15, 2025

**Attendance:** All except Aly
**Note taker:** Kaothar 

### Notes

This meeting focused on:

*   **Timeline name not displayed correctly bug:** After inputting timeline name, it does not show in saved timelines page.
*   **Active users:** We reached 100 signed up users! People are liking our product!
*   **User feedback:** User pointed out that they have trouble with drag and drop features. Somehow it's lagging for a bit.
*   **Git conventions:** Please first commit to dev-main, not to main directly.

### Action Items

| Task                                   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Assignee    |
| :------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------- |
| timeline name bug         | someone please fix it | unassigned |
| timeline drag and drog fix        | someone please look into the issue | unassigned |

---
## Mar 23, 2025

**Attendance:** All except Aly
**Note taker:** Dimitri 

### Notes

This meeting focused on:

*   **Final stages** Now the website is 90% ready, not much coding is needed.
*   **Active users:** Please we need to expand our users. Use the coding time to get more users to sign up
*   **User feedback:** Another user took a look at our codebase and suggested us to use ESlint and Prettier to make the code nicer!
*   **Git conventions:** Again, remember to remove branches when you merge

### Action Items

| Task                                   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Assignee    |
| :------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------- |
| active users         | get more users to sign up! | unassigned |

---
## Mar 30, 2025

**Attendance:** All except Aly
**Note taker:** Shivam 

### Notes

This meeting focused on:

*   **Presentation day:** Poster design and demo video recording
*   **Final stages:**  Prepare for presentation and release 3 submission!
*   **Active users:** Please we need to expand our users. Use the coding time to get more users to sign up
*   **Git conventions:** At final stages, all commits should be pushed main with 2 reviewers checking the code. 

### Action Items

| Task                                   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Assignee    |
| :------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------- |
| active users         | get more users to sign up! | unassigned |
| presentation day and release 3         | wrap up your work and contribute to the presentation | @All |

---
## Apr 6, 2025

**Attendance:** All except Aly
**Note taker:** Gulnoor 

### Notes

Last meeting of capstone: 

*   **Presentation day:** Well done on the presentation guys
*   **Release 3:**  Record the code walk through and prepare the powerpoint
*   **Active users:** We have almost 300 actives by now, well done on that

### Action Items

| Task                                   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Assignee    |
| :------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------- |
| release 3 powerpoint and code walk through        | write the part you worked on in the powerpoint | @All |

