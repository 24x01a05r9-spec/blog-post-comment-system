Blog Platform with Comments

A full-stack blogging platform that allows users to create, edit, and delete blog posts while enabling readers to interact through comments. The application includes user authentication, RESTful APIs, and database integration.

Features

User Authentication

* User Registration
* User Login and Logout
* Secure Password Management

Blog Management

* Create Blog Posts
* Edit Blog Posts
* Delete Blog Posts
* View All Posts

Comment System

* Add Comments to Posts
* View Comments
* User Interaction and Engagement

Backend Features

* RESTful API Architecture
* Database Integration
* CRUD Operations for Posts and Comments

Technology Stack

Frontend

* HTML
* CSS
* JavaScript
* Bootstrap

Backend

* Flask (Python) or Node.js (Express)

Database

* MySQL / MongoDB

Project Structure

blog-platform-with-comments/

├── frontend/

│   ├── index.html

│   ├── styles.css

│   └── script.js

├── backend/

│   ├── app.py

│   ├── routes/

│   ├── models/

│   └── database/

├── README.md

└── requirements.txt

Installation

1. Clone the repository

git clone https://github.com/yourusername/blog-platform-with-comments.git

2. Navigate to the project folder

cd blog-platform-with-comments

3. Install dependencies

pip install -r requirements.txt

4. Run the application

python app.py

API Endpoints

Authentication

* POST /register
* POST /login

Blog Posts

* GET /posts
* POST /posts
* PUT /posts/{id}
* DELETE /posts/{id}

Comments

* GET /comments/{post_id}
* POST /comments

Database Tables

Users

* id
* username
* email
* password

Posts

* id
* title
* content
* author_id
* created_at

Comments

* id
* post_id
* user_id
* comment_text
* created_at

Learning Outcomes

* Full-Stack Web Development
* User Authentication
* RESTful API Development
* Database Design and Integration
* CRUD Operations
* Content Management Systems

Future Enhancements

* User Profiles
* Rich Text Editor
* Like and Share Features
* Search Functionality
* Admin Dashboard

Author

Developed as a Full-Stack Web Development Project for learning content management and user interaction systems.
