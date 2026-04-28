# Student Grading System API
A Spring Boot backend application for managing students, courses, enrollments, grades, GPA calculation, and transcript generation.

## Features
-Student management
-Course management
-Student enrollment
-Grade assigment
-GPA calculation
-Transcript generation
-Validation and exception handling
-DTO architecture With MapStruct

## Tech Stack
-Java
-Spring Boot
-Spring Data JPA
-MySQL
-MapStruct
-Lombok
-Maven

##API Endpoints

###Students
-POST /api/students
-GET /api/students
-GET /api/students/{id}
-PUT /api/students/{id}
-DELETE /api/students/{id}

###Courses
-POST /api/courses
-GET /api/courses
-GET /api/courses/{id}
-PUT /api/courses/{id}
-DELETE /api/courses/{id}

###Enrolments
-POST /api/enrollments
-GET /api/enrollments/student/{studentId}
-GET /api/enrollments/course/{courseId}
-PUT /api/enrollments/{id}/grade
-GET /api/enrolments/student/{studentId}/gpa
-GET /api/enrolments/student/{studentId}/transcript

##How To Run
1. Clone the Repository
2. Configure database in application properties
3. Runt the application

   ###Author

   David Chikamai
