# Task Dependency Management System

## Project Description
The Task Dependency Management System is a web application built using the Django framework.
The project demonstrates how tasks can have dependencies and how Django handles URLs,
views, and templates to display web pages.

## Objective
- To learn Django project structure
- To understand URL routing and views
- To display web pages using Django templates
- To manage task dependencies conceptually

## Technologies Used
- Python
- Django
- HTML (Django Templates)
- SQLite Database

## Project Structure
taskdependencysystem/
├── backend/
│   ├── manage.py
│   ├── backend/
│   └── tasks/
└── README.md

## How to Run the Project
1. Open PowerShell
2. Navigate to the backend folder:
   cd backend
3. Run the server:
   python manage.py runserver
4. Open browser and visit:
   http://127.0.0.1:8000/

## Example Output
When accessing the URL:
http://127.0.0.1:8000/api/add-dependency/1/

The web page displays:
"Dependency added for task 1"

## Future Enhancements
- Add task models
- Store dependencies in database
- Add user authentication
- Improve UI with CSS

## Conclusion
This project helps beginners understand Django web development and provides a foundation
for building more advanced applications.
