- When editing diagrams in this page, please make sure to specify in the commit message what you changed and the reasoning behind the change.

# Domain Model
- [Link to access the UML Diagram](https://drive.google.com/file/d/1Tz-5bPauTs9OHsdj9WokRqskaDVpIpW1/view?usp=drive_link)
![Domain Model Image](https://github.com/DobDub/TrackMyDegree/blob/main/Images/DomainModel.png?raw=true)

# Architecture Diagram
- [Link to access the Architecture Diagram](https://app.diagrams.net/#G1Tz-5bPauTs9OHsdj9WokRqskaDVpIpW1#%7B%22pageId%22%3A%22eECf3dq_J2DfvkdtbF_Q%22%7D) 

![TrackMyDegreeUMLs-Architecture-Diagram drawio](https://github.com/user-attachments/assets/33882e54-da5f-4e20-aa02-e4de52b5222c)

# ER Diagram
![image](https://github.com/user-attachments/assets/4c76fce5-d9e1-4d92-ab16-a397969bad57)

- The following is the code you need to copy into [dbdiagram.io](dbdiagram.io) so you can edit ER diagram. Make sure to update the code as well as the image when necessary

```
Table Degree {
  id           varchar [pk]
  name         varchar [not null, unique]
  totalCredits float   [not null]
  isAddon      bit     [not null, default: 0]
}

Table Course {
  code        varchar [pk, not null] // (VARCHAR(7))
  title       varchar              // (VARCHAR(255))
  credits     float   [not null]
  description varchar [not null]   // (VARCHAR(2055))
}

Table Requisite {
  id              varchar [pk]
  code1           varchar [not null] // FK to Course(code)
  code2           varchar            // FK to Course(code), nullable
  type            varchar [not null] // (Check: value in ('pre', 'co'))
  group_id        varchar
  creditsRequired float
  // Unique constraint on (code1, code2, type, group_id, creditsRequired)
  // Check: (creditsRequired IS NOT NULL AND code2 IS NULL) OR (creditsRequired IS NULL AND code2 IS NOT NULL)
}

Table CoursePool {
  id   varchar [pk]
  name varchar [not null, unique]
}

Table DegreeXCoursePool {
  id          varchar [pk]
  degree      varchar           // FK to Degree(id)
  coursepool  varchar           // FK to CoursePool(id)
  creditsRequired float [not null]
  // Unique constraint on (degree, coursepool)
}

Table CourseXCoursePool {
  id         varchar [pk]
  coursecode varchar           // FK to Course(code)
  coursepool varchar           // FK to CoursePool(id)
  groupId    varchar
  // Unique constraints on (coursecode, coursepool) and (coursecode, coursepool, groupId)
}

Table AppUser {
  id       varchar [pk]
  email    varchar [not null, unique]
  password varchar [not null]
  fullname varchar [not null]
  degree   varchar           // FK to Degree(id)
  type     varchar [not null] // (Check: value in ('student', 'advisor', 'admin'))
}

Table Timeline {
  id             varchar [pk]
  user_id        varchar [not null] // FK to AppUser(id)
  degree_id      varchar [not null] // FK to Degree(id)
  name           varchar [not null]
  isExtendedCredit bit   [not null, default: 0]
  last_modified  datetime          // (DATETIME2)
}

Table TimelineItems {
  id          varchar [pk]
  timeline_id varchar [not null] // FK to Timeline(id)
  season      varchar [not null] // (Check: value in ('fall', 'winter', 'summer1', 'summer2', 'fall/winter', 'summer', 'exempted'))
  year        int     [not null]
  // Unique constraint on (timeline_id, season, year)
}

Table TimelineItemXCourses {
  timeline_item_id varchar [not null] // FK to TimelineItems(id)
  coursecode       varchar [not null] // FK to Course(code)

  indexes {
    (timeline_item_id, coursecode) [pk]
  }
}

Table Deficiency {
  id              varchar [pk]
  coursepool      varchar           // FK to CoursePool(id)
  user_id         varchar           // FK to AppUser(id)
  creditsRequired float   [not null]
  // Unique constraint on (user_id, coursepool)
}

Table Exemption {
  id         varchar [pk]
  coursecode varchar           // FK to Course(code)
  user_id    varchar           // FK to AppUser(id)
  // Unique constraint on (user_id, coursecode)
}

Table Feedback {
  id           varchar [pk]
  user_id      varchar           // FK to AppUser(id), nullable
  message      text    [not null]
}

Ref: Requisite.code1 > Course.code
Ref: Requisite.code2 > Course.code

Ref: DegreeXCoursePool.degree > Degree.id
Ref: DegreeXCoursePool.coursepool > CoursePool.id [delete: cascade]

Ref: CourseXCoursePool.coursecode > Course.code
Ref: CourseXCoursePool.coursepool > CoursePool.id [delete: cascade]

Ref: AppUser.degree > Degree.id

Ref: Timeline.user_id > AppUser.id [delete: cascade]
Ref: Timeline.degree_id > Degree.id

Ref: TimelineItems.timeline_id > Timeline.id [delete: cascade]

Ref: TimelineItemXCourses.timeline_item_id > TimelineItems.id [delete: cascade]
Ref: TimelineItemXCourses.coursecode > Course.code

Ref: Deficiency.coursepool > CoursePool.id
Ref: Deficiency.user_id > AppUser.id

Ref: Exemption.coursecode > Course.code
Ref: Exemption.user_id > AppUser.id

Ref: Feedback.user_id > AppUser.id [delete: set null]

```

# Mockups

Mockup designs were made using Figma: [TrackMyDegree-Mockup](https://www.figma.com/design/sgd3C3BYEPqSounsuIq6Kp/TrackMyDegree?node-id=0-1&t=eBk2gECMGuouPf0m-1)