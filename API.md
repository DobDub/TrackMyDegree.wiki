Creating a well-organized and visually appealing GitHub Wiki for your APIs is a great idea! Below is a structured and clean documentation format for your APIs. You can copy and paste this into your GitHub Wiki pages.

---

# API Documentation

This document provides detailed information about the available APIs, their request/response structures, and examples.

---

## Table of Contents
1. [User Data](#user-data)
2. [Degree Pools](#degree-pools)
3. [Timeline](#timeline)
4. [Courses](#courses)
5. [Requisites](#requisites)
6. [Exemptions](#exemptions)
7. [Authentication](#authentication)
   - [Signup](#signup)
   - [Login](#login)

---

## User Data

### Endpoint
`GET /data/userData`

### Request Body
```json
{
    "id": "1"
}
```

### Response
```json
{
    "timeline": [
        {
            "season": "winter",
            "year": 2024,
            "coursecode": "COMP335"
        }
    ],
    "deficiencies": [
        {
            "coursepool": "2",
            "creditsRequired": 3
        }
    ],
    "exemptions": [
        {
            "coursecode": "COMP335"
        }
    ],
    "degree": {
        "id": "1",
        "name": "Bachelor of Science in Computer Science",
        "totalCredits": 120
    }
}
```

---

## Degree Pools

### Endpoint
`GET /degree/getPools`

### Request Body
```json
{
    "degree_id": "1"
}
```

### Response
```json
{
    "Core Courses": [
        "COMP335"
    ],
    "Electives": [
        "SOEN363"
    ]
}
```

---

## Timeline

### Endpoint
`GET /timeline/getAll`

### Request Body
```json
{
    "user_id": "1"
}
```

### Response
```json
{
    "winter 2024": [
        {
            "timeline_item_id": "1",
            "coursecode": "COMP335"
        }
    ]
}
```

---

## Courses

### Endpoint
`GET /courses/get`

### Request Body
```json
{
    "code": "COMP335"
}
```

### Response
```json
{
    "code": "COMP335",
    "credits": 3,
    "description": "Introduction to Programming",
    "requisites": [
        {
            "type": "pre",
            "code": "SOEN363",
            "description": "Database Systems"
        }
    ]
}
```

---

## Requisites

### Endpoint
`GET /requisite/read`

### Request Body
```json
{
    "code1": "COMP335"
}
```

### Response
```json
{
    "message": "Requisites read successfully.",
    "requisites": [
        {
            "id": "1",
            "code1": "COMP335",
            "code2": "SOEN363",
            "type": "pre"
        }
    ]
}
```

---

## Exemptions

### Endpoint
`GET /exemption/getAll`

### Request Body
```json
{
    "user_id": "1"
}
```

### Response
```json
{
    "message": "Exemption read successfully.",
    "exemption": [
        {
            "id": "1",
            "coursecode": "COMP335",
            "user_id": "1"
        }
    ]
}
```

---

## Authentication

### Signup

#### Endpoint
`POST /auth/signup`

#### Request Body
```json
{
    "email": "example222@example.com",
    "password": "pass",
    "fullname": "Random User",
    "type": "student"
}
```

#### Response
```json
{
    "id": "b4edb268-4f42-484b-826b-f6ab8aa2dab4"
}
```

---

### Login

#### Endpoint
`POST /auth/login`

#### Request Body
```json
{
    "email": "example222@example.com",
    "password": "pass"
}
```

#### Response
```json
{
    "id": "b4edb268-4f42-484b-826b-f6ab8aa2dab4",
    "email": "example222@example.com",
    "password": "$2a$10$IoW.6LFUXlkb1K3GOgdOzON0HVF0HhQ1oMBr/5hYnZAt4SkHvzAHG",
    "fullname": "Random User",
    "degree": null,
    "type": "student"
}
```

---

This structure is clean, easy to navigate, and provides all the necessary details for each API endpoint. You can further enhance it with additional sections like error handling, rate limits, or authentication requirements if needed.