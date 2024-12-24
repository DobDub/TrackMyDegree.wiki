- When editing diagrams in this page, please make sure to specify in the commit message what you changed and the reasoning behind the change.

# Domain Model
- [Link to access the UML Diagram](https://drive.google.com/file/d/1Tz-5bPauTs9OHsdj9WokRqskaDVpIpW1/view?usp=drive_link)
![Domain Model Image](https://github.com/DobDub/TrackMyDegree/blob/main/Images/DomainModel.png?raw=true)

# Architecture Diagram
- [Link to access the Architecture Diagram](https://app.diagrams.net/#G1Tz-5bPauTs9OHsdj9WokRqskaDVpIpW1#%7B%22pageId%22%3A%22eECf3dq_J2DfvkdtbF_Q%22%7D) 

![TrackMyDegreeUMLs-Architecture-Diagram drawio](https://github.com/user-attachments/assets/33882e54-da5f-4e20-aa02-e4de52b5222c)

# ER Diagram
![ER Diagram Image](https://github.com/DobDub/TrackMyDegree/blob/main/Images/ERDiagram.png?raw=true)

- The following is the code you need to copy into [dbdiagram.io](dbdiagram.io) so you can edit ER diagram. Make sure to update the code as well as the image when necessary

```
Table "Degree" {
  "id" VARCHAR(255) [pk]
  "name" TEXT [unique, not null]
  "totalCredits" int [not null]
}

Table "Course" {
  "code" VARCHAR(5) [pk]
  "credits" int [not null]
  "description" TEXT [not null]

}

Table "Requisite"{
  "id" VARCHAR(255) [pk]
  "code1" VARCHAR(5) [ref:- Course.code]
  "code2" VARCHAR(5) [ref:- Course.code]
  "type" enum('pre', 'co')
  
}


Table "DegreeXCoursePool"{
  "id" VARCHAR(255) [pk]
  "degree" VARCHAR(255) [ref:- Degree.id]
  "coursepool" VARCHAR(255) [ref:- CoursePool.id]
  "creditsRequired" int [not null]
  "required" bool [not null]
  Indexes {
    (degree, coursepool) [unique]
  }
}

Table "CoursePool"{
  "id" VARCHAR(255) [pk]
  "name" TEXT [not null , unique]  
  "coursecode" VARCHAR(5) [ref:- Course.code]
  Indexes {
    (coursecode, name) [unique]
  }
}

Table "AppUser"{
  "id" VARCHAR(255) [pk]
  "email" VARCHAR(255)
  "password" VARCHAR(255)
  "firstName" text [not null]
  "lastName" text [not null]
  "type" enum (student, advisor, admin) [not null]
}

Table "Timeline"{
  "id" VARCHAR(255) [pk]
  "season" enum (fall, winter, summer1, summer2,"fall/winter", summer) [not null]
  "year" int [not null]
  "coursecode" VARCHAR(5) [ref:- Course.code]
  "user" VARCHAR(255) [ref:- AppUser.id]
  Indexes {
    (user, coursecode, season, year) [unique]
  }
}

Table "Deficiency"{
  "id" VARCHAR(255) [pk]
  "coursepool" VARCHAR(255) [ref:- CoursePool.id]
  "user" VARCHAR(255) [ref:- AppUser.id]
  "creditsRequired" int [not null]
  Indexes {
    (user, coursepool) [unique]
  }
}


Table "Exemption"{
  "id" VARCHAR(255) [pk]
  "coursecode" VARCHAR(5) [ref:- Course.code]
  "user" VARCHAR(255) [ref:- AppUser.id]
  Indexes {
    (user, coursecode) [unique]
  }
}

```

# Mockups

Mockup designs were made using Figma: [TrackMyDegree-Mockup](https://www.figma.com/design/sgd3C3BYEPqSounsuIq6Kp/TrackMyDegree?node-id=0-1&t=eBk2gECMGuouPf0m-1)