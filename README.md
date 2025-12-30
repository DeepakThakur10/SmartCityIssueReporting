#Here We Are Introducing A Solution To A Very Basic Problem But That Effect Our Daily Life
🏙️ Smart City Issue Reporting System

A simple Smart City Issue Reporting application where users can report city-related issues and admins can manage and resolve them using a secure backend.

This project is built as part of learning Android Development + REST APIs + Firebase + Java Servlets.

📌 Project Overview

The Smart City Issue Reporting System allows:

Users to register/login and report issues like road damage, water leakage, street light problems, etc.

Admins to log in securely, view all issues, update their status, and delete resolved issues.

Real-time backend using REST APIs with Firestore as the database.

This project focuses on understanding full-stack application flow, not a final-year level project.

🛠️ Tech Stack Used
Frontend (Android App)

Kotlin

Android Studio

RecyclerView

ViewBinding

Retrofit

Coroutines

Backend

Java (Servlets)

Maven

Jetty Server

Firebase Firestore

Firebase Admin SDK

JWT Authentication

REST APIs

🔗 REST APIs Used

Yes ✅ This project uses REST APIs

Method	Endpoint	Description
POST	/api/issues	Add new issue (User)
GET	/api/issues/all	Fetch all issues
PUT	/api/issues/status	Update issue status (Admin)
DELETE	/api/issues/delete?id={id}	Delete issue (Admin)
POST	/api/admin/login	Admin login (JWT based)
📂 Project Structure
Backend (Maven Project)
backend-smart-city/
 ├── src/main/java
 │   ├── servlets
 │   ├── security
 │   ├── config
 ├── src/main/resources
 │   └── serviceAccountKey.json
 ├── pom.xml

Android App
app/
 ├── activities
 ├── adapters
 ├── models
 ├── network
 ├── layouts

⚙️ Maven Commands Used
mvn clean
mvn compile
mvn jetty:run


Server runs on:

http://localhost:9090


For Android Emulator:

http://10.0.2.2:9090

🔐 Authentication

Admin authentication is implemented using JWT tokens

Admin token is stored securely in SharedPreferences

Token is attached to API requests using an OkHttp Interceptor

Users do NOT register as admin (admin is fixed)

🧪 Testing APIs Using Postman

Example: Post Issue API

POST http://localhost:9090/api/issues


Body (JSON):

{
  "title": "Water Leakage",
  "description": "Pipe leaking near main road",
  "location": "Sector 10",
  "userId": "USER_123",
  "status": "PENDING"
}

🚀 Features Implemented

User Login & Registration (Firebase Auth)

Issue Posting by Users

Admin Login with JWT

Admin Dashboard

Update Issue Status (Resolved)

Delete Issue

Firestore Database Integration

REST API Architecture

📚 What I Learned

How REST APIs work in real projects

Connecting Android apps with backend servers

JWT based authentication

Firebase Firestore integration

Android RecyclerView & Adapters

Maven build lifecycle

Debugging backend & frontend together

👨‍🎓 Project Type

Academic Learning Project

3rd Year B.Tech

Not a Final Year Project

📌 Future Improvements

Push notifications on issue resolution

Image upload with issues

Role-based dashboards

Better UI/UX

Pagination & filters

🙌 Author

Name: (Your Name)
Branch: B.Tech
Year: 3rd Year
