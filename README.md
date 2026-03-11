# Student-enrollment-course-management-

Student Enrollment Course Management System (Salesforce)

Project Overview

The Student Enrollment Course Management System is a Salesforce-based application designed to manage student records, course information, and enrollment processes efficiently.
This system allows administrators to create and manage student profiles, define courses, and enroll students in different courses. It simplifies the process of tracking enrollments and maintaining organized educational records.

Problem Statement

Educational institutions often manage student enrollment manually or using disconnected systems. This can lead to data inconsistency, errors, and difficulty in tracking student course registrations.
This project solves the problem by providing a centralized system in Salesforce where all student and course information can be stored and managed easily.

Objectives

To manage student information in a structured way
To create and maintain course details
To automate the student enrollment process
To track student-course relationships
To generate reports for better decision making
System Architecture
The system is built using the Salesforce platform with custom objects and automation tools.

Main Components:

Custom Objects
Salesforce Flow
Validation Rules
Reports and Dashboards
Custom Objects

1. Student

Stores student details.
Fields:
Student Name
Email
Phone Number
Address
Enrollment Date

2. Course

Stores course information.
Fields:
Course Name
Course Duration
Course Fee
Course Description

3. Enrollment

Maintains relationship between Student and Course.
Fields:
Student Name (Lookup)
Course Name (Lookup)
Enrollment Date
Enrollment Status

Features

Student Registration Management
Course Creation and Management
Student Enrollment into Courses
Enrollment Status Tracking
Data Validation using Rules
Automated Processes using Salesforce Flow

Workflow

Admin creates student records.
Admin creates course records.
Student is enrolled into a selected course.
Enrollment details are stored in the system.
Reports and dashboards help monitor enrollments.

Implementation Step

Create Custom Objects (Student, Course, Enrollment)
Define fields for each object
Create relationships using Lookup fields
Implement validation rules
Build automation using Salesforce Flow
Create reports and dashboards

Advantages

Centralized data management
Easy course enrollment tracking
Reduces manual errors
Improves administrative efficiency
Scalable for large number of students

Future Enhancements

Student self-registration portal
Online payment integration
Automated email notifications
Mobile application support

Conclusion

The Student Enrollment Course Management System built using Salesforce provides an efficient and scalable solution for managing student-course enrollments. It simplifies administrative tasks and ensures accurate data management.

Author

Arul praveen (team leader)
Dinesh Kumar (team member)
sathiyamoorthy (team member)
lokeshwary (team member)
Salesforce Project – Naan Mudhalvan Program