**# Group 28 Capstone Project Wiki**


# Fall 2024 Update (Semester 2)

## Overview of This Semester
This semester marked the beginning of the fully rebuilt version of the app. Over the summer, the team restarted the entire project from scratch using a cleaner architecture, improved file structure, and a more stable Expo + Firebase setup. When the Fall semester began in September, the foundation of the app was already working, so the focus shifted toward building real features, refining the UI, and preparing the application for internal testing with Residence Life staff.

Throughout the term, we continued to hold meetings every two weeks and also met with members of the Residence Life team for feedback. Our original client went on medical leave early in the semester, so we presented our progress to other members of the Residence Life staff instead.

---

## Major Features Implemented This Semester

### Feed (Posts + Likes)
A working feed where staff can publish posts, updates, announcements, and reminders. Students can view all posts and “like” them. Data syncs through Firestore so updates appear instantly.

### Calendar (Monthly View)
A calendar that displays all residence events for the month. Events contain a title, description, time, and optional location. This is one of the primary navigation tools for students.

### Resources Page (FAQ + PDFs)
The Resources section includes a searchable list of questions and answers. Each resource entry may include:
- A text explanation  
- A downloadable PDF stored in Firebase Storage

This feature was specifically requested by the Residence Life team.

### Profile Page (Basic Info)
The profile page now contains:
- Full name 
- Position 
- Residence  
- Email
- Image

Users can edit their information as needed. Avatars were removed for simplicity.

### Room Reservation System
Supports buildings that offer reservable rooms (study rooms, multipurpose rooms, music rooms, etc.). Users can check availability, reserve a room, and view upcoming reservations.

### Availability Checker
A module that shows the live status of shared equipment and spaces such as printers or laundry rooms. Status can be:

### Duty Shifts
CAs can view and manage their duty shifts directly in the app. They can quickly see upcoming assigned shifts and keep track of their responsibilities.

### Time-Off Requests 
CAs can submit time-off requests. Each request includes:
- Dates requested  
- Optional notes  
- Status (pending, approved, denied)

---

## Architecture Updates
The new architecture is built on:
- **Expo + React Native**
- **Expo Router** for file-based navigation
- **Firebase Authentication**
- **Firebase Storage** for PDFs
- **Real-time listeners** for availability data

The new structure is much cleaner and easier to maintain than last year’s prototype.

---

## Progress Summary
From September to the end of November, the team:
- Implemented all major core features  
- Improved UI consistency across the app  
- Resolved Firebase integration issues  
- Completed bi-weekly internal testing  


The app is now stable, functional.

---



# Project Overview

## **Team Members**

Adam Jami

Abdelaziz Amine

Tachfine Bihya

Since all team members have similar skill sets, roles will overlap, and all members will contribute to all aspects of development.

## **Project Description**

The capstone project is a residence management application designed for the University of Ottawa Residence Services. The app aims to streamline communication and task management for residence staff, including coordinators, team leads, and community advisors (CAs), while also enhancing the living experience for residents.

## **Key Features & Benefits**

### # Requirements for Staff Users
Centralization of Resources

A unified platform to store and manage important documents, guidelines, and tools for staff members.

Task Management System

Tasks assigned to staff members.

Monitored and updated by coordinators.

Status tracking for ongoing and completed tasks.

Event Advertisement

A feed displaying upcoming events and announcements.

Ability to pin important events or updates.

Notifications for urgent announcements.

Activity Registration

System for tracking student sign-ups for events and programs.

Real-time attendance tracking for staff members.

Quick Access to Resources

Immediate access to safety and protection resources.

Contact directory for emergency services and support.

### Requirements for Student Users

Organization of Drop-in Sessions

Scheduling system for drop-in sessions with staff.

Notifications and reminders for booked sessions.

Event Sharing and Access

View all campus events in one centralized location.

RSVP and receive event reminders.

Access to Resources

Easy access to academic, social, and mental health support resources.

Categorized and searchable resource database.

Roommate Coordination System

A platform for students to manage shared responsibilities with roommates.

Messaging and scheduling tools for roommate communication.

Chores System

Ability to assign and track household chores.

Notifications for upcoming or overdue tasks.

Centralized Resources

A unified space for important student-related documents, guides, and tools.

## **Project Architecture**

**Current Status**

The architecture is still under discussion between the team and the IT department. With are using React Native and Firebase to move quickly while it is still pending

During the summer, testing will be conducted with actual residents to gather feedback and assess usability before the initial release.

**Database and IT Compliance**

The University IT Department's database resources must be used for compliance reasons.

However, access to university IT resources won't be available until at least September.

Temporary Solution: Firebase will be used for development until university resources become available.

**Risk Management**

Primary Risk: Data Confidentiality

The application will handle real resident data, requiring strict security measures.

Unauthorized access must be prevented through encryption and authentication mechanisms.

Compliance with University of Ottawa IT security policies is mandatory.

Project Timeline & Deliverables

August 2025: First version of the app delivered to the client.

This version will be functional but not final, allowing the residence team to start using it when the school year begins.

December 2025: Final version delivered.

Fully refined based on feedback from the initial release.

Compliance with university IT infrastructure finalized.

**Next Steps**


Continue development using Firebase until university IT resources are accessible.

Implement security measures to ensure data confidentiality.

Conduct testing with actual residents during the summer to collect feedback.

Prepare the first version of the app for release in August 2025.

Beta test in June

