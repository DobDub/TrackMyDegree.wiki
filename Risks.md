## Data Breach
- **Risk Description**: Our service will include users creating profiles and entering personal information related to their degree. This includes their name, student ID, degree concentration, and classes they have either already taken or plan to take.
- **Impact**: The user’s private information could be leaked or stolen.
- **Mitigation Strategies**:
  - Data will be encrypted when moving across networks.
  - No accounts will have access to other users' information (including admin).
  - All user inputs will be validated to prevent injection attacks.

## Data Loss
- **Risk Description**: Users will be planning their degrees through our timeline system. These timelines can be saved so users can review and/or edit them later. These timelines, along with general user profile information, could potentially be lost.
- **Impact**: Users may be upset that their time and energy have been wasted.
- **Mitigation Strategies**:
  - Database editing will be blocked for non-admin users.
  - Database backups will be taken regularly.
  - Mitigations for data breaches also apply here.

## Misinformation by Admins/Authorized Users
- **Risk Description**: Admins or any authorized user who uploads/updates information to the application, such as course prerequisites, degree requirements, and course sequences, can cause students to plan based on false information.
- **Impact**: Students may enroll in incorrect courses, potentially delaying their degree completion.
- **Mitigation Strategies**:
  - Validate uploads or updates with a review process involving admins (potentially department coordinators).
  - Develop a training guideline for admins to minimize human error when updating course information.
  - Schedule periodic reviews of degree requirements and course information to ensure validity and accuracy.

## Application Errors
- **Risk Description**: Errors in the application’s logic can result in incorrect display of course information, degree requirements, or progress tracking.
- **Impact**: Development errors may lead to degree planning with invalid information, potentially delaying graduation and incurring additional costs for students.
- **Mitigation Strategies**:
  - Implement a robust testing system focused on degree progress calculations, optimal course paths, and course information.
  - Establish a forum for users to report and discuss issues related to the application, which can then be used to identify and fix problems directly.

## Outdated Course Information
- **Risk Description**: The undergraduate calendar is updated every year. This is where program requirements, course pre/co requisites as well course credits are published by the university. If TrackMyDegree doesn't have up-to-date data, students degree planning would be jeopardized.
- **Impact**: If students don't trust that the data on TrackMyDegree is always in sync with the latest university updates, the traction and reach would take a hit and our userbase would fall.   
- **Mitigation Strategies**:
	- Periodic Manual importing of updated data from university website
	- Periodic automatic scraping of updated data from university website
	- exposing our database to university admins that will keep our data up to date

After meeting with our stakeholder, Associate Dean Ali Akgunduz, he advised that this burden could be delegated to the university. Thus ensuring that the same entity updating the undergraduate calendar would update TrackMyDegree's data in concurrency. Eliminating the human error from strategy 1 and eliminating the burden of maintaining the scraping script from strategy 2.