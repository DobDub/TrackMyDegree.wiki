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


## Impersonation
- **Risk Description**: A user could create an account pretending to be another student.
- **Impact**: Student accounts can be stolen by claiming a student ID before the real student can. Fake/unwanted requests can be sent to academic advisors.
- **Mitigation Strategies**:
  - Student ID will be unique, like an email. Require students to upload a transcript to verify their student ID. 
  - If this software is ever officially endorsed by Concordia, their verification system could be adopted instead.