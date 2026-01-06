🏗️ Labour App

Labour App is a full-stack platform that connects daily wage workers with employers. The application enables employers to post jobs and manage applicants, while workers can find jobs, apply, and receive ratings and feedback for their work.

This project is built with Spring Boot (Backend), MySQL (Database), and is ready for frontend integration with Angular.

📌 Features
Employer

Post, update, and close jobs

View applicants for their jobs

Accept or reject job applications

Rate workers and provide feedback

Worker

Browse open jobs

Apply for jobs

Track application status

View ratings and feedback from employers

Security

Role-based access control

JWT Authentication for secure API access

🛠️ Tech Stack
Layer	Technology
Backend	Spring Boot 3.x, Java 17
Database	MySQL
Security	JWT Authentication
Future Frontend	Angular
📦 Project Structure
com.labourapp
│
├── controller       # REST controllers
├── service          # Business logic
├── repository       # JPA repositories
├── model            # Entities and enums
├── dto              # Request/Response objects

⚙️ Backend APIs
Authentication

POST /api/auth/register – Register user (worker/employer)

POST /api/auth/login – Login and get JWT token

Jobs

POST /api/jobs – Employer: Create job

PUT /api/jobs/{id} – Employer: Update job

PUT /api/jobs/{id}/close – Employer: Close job

GET /api/jobs – Worker: View open jobs

Job Applications

POST /api/applications/job/{jobId} – Worker: Apply for a job

GET /api/applications/job/{jobId} – Employer: View applicants

PUT /api/applications/{applicationId}?status=ACCEPTED/REJECTED – Employer: Accept/Reject

GET /api/applications/my – Worker: View applied jobs

Ratings & Feedback

POST /api/ratings – Employer: Rate worker

GET /api/ratings/my – Worker: View ratings

GET /api/ratings/my/average – Worker: View average rating

🔐 All secured endpoints require Authorization: Bearer <JWT_TOKEN>

💡 How to Run Locally

Clone the repo

git clone https://github.com/rajanshrmaa/labour-app.git
cd labour-app


Set up MySQL Database

Create database labour_app

Update application.properties with DB credentials

spring.datasource.url=jdbc:mysql://localhost:3306/labour_app
spring.datasource.username=root
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update


Build & Run

mvn clean install
mvn spring-boot:run


Test APIs

Use Postman to test endpoints

Add JWT token in Authorization header for secured APIs

🚀 Next Steps

Integrate Angular frontend

Add notifications for job updates

Improve worker skill verification & profile management

📌 Learnings

Role-based workflow and secure REST APIs

Real-world job application and rating system

Spring Boot + MySQL integration

JWT Authentication and authorization

Absolutely, Rajan! Let’s create a professional and clear README for your Labour App GitHub repo. I’ll make it structured, easy to understand, and developer-friendly.

🏗️ Labour App

Labour App is a full-stack platform that connects daily wage workers with employers. The application enables employers to post jobs and manage applicants, while workers can find jobs, apply, and receive ratings and feedback for their work.

This project is built with Spring Boot (Backend), MySQL (Database), and is ready for frontend integration with Angular.

📌 Features
Employer

Post, update, and close jobs

View applicants for their jobs

Accept or reject job applications

Rate workers and provide feedback

Worker

Browse open jobs

Apply for jobs

Track application status

View ratings and feedback from employers

Security

Role-based access control

JWT Authentication for secure API access

🛠️ Tech Stack
Layer	Technology
Backend	Spring Boot 3.x, Java 17
Database	MySQL
Security	JWT Authentication
Future Frontend	Angular
📦 Project Structure
com.labourapp
│
├── controller       # REST controllers
├── service          # Business logic
├── repository       # JPA repositories
├── model            # Entities and enums
├── dto              # Request/Response objects

⚙️ Backend APIs
Authentication

POST /api/auth/register – Register user (worker/employer)

POST /api/auth/login – Login and get JWT token

Jobs

POST /api/jobs – Employer: Create job

PUT /api/jobs/{id} – Employer: Update job

PUT /api/jobs/{id}/close – Employer: Close job

GET /api/jobs – Worker: View open jobs

Job Applications

POST /api/applications/job/{jobId} – Worker: Apply for a job

GET /api/applications/job/{jobId} – Employer: View applicants

PUT /api/applications/{applicationId}?status=ACCEPTED/REJECTED – Employer: Accept/Reject

GET /api/applications/my – Worker: View applied jobs

Ratings & Feedback

POST /api/ratings – Employer: Rate worker

GET /api/ratings/my – Worker: View ratings

GET /api/ratings/my/average – Worker: View average rating

🔐 All secured endpoints require Authorization: Bearer <JWT_TOKEN>

💡 How to Run Locally

Clone the repo

git clone https://github.com/rajanshrmaa/labour-app.git
cd labour-app


Set up MySQL Database

Create database labour_app

Update application.properties with DB credentials

spring.datasource.url=jdbc:mysql://localhost:3306/labour_app
spring.datasource.username=root
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update


Build & Run

mvn clean install
mvn spring-boot:run


Test APIs

Use Postman to test endpoints

Add JWT token in Authorization header for secured APIs

🚀 Next Steps

Integrate Angular frontend

Add notifications for job updates

Improve worker skill verification & profile management

📌 Learnings

Role-based workflow and secure REST APIs

Real-world job application and rating system

Spring Boot + MySQL integration

JWT Authentication and authorization

📂 Screenshots / Postman Examples

(Optional: You can add images of Postman responses or UI later)

📫 Contact

Rajan Sharma

Email: rajans8889@gmail.com 

GitHub: github.com/rajanshrmaa

LinkedIn: linkedin.com/in/rajanshrmaa
