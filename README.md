# Django To-Do App

📌 Overview

This project is a Django-based To-Do application that allows users to create, complete, and delete tasks efficiently.
It was developed, containerized, and deployed through multiple stages — demonstrating skills in Django, Docker, Jenkins, AWS EC2, and Python 3 automation pipelines.

🚀 Project Stages
Stage 1 – Django To-Do App Build

In this stage, the Django project and app were created and configured locally.
Key components include the project folder structure, manage.py, requirements.txt, and .gitignore.

Highlights:

Built using Django framework on Python 3

Organized clean folder structure

Created initial models, views, and templates for the To-Do app

Defined dependencies in requirements.txt

📷 Screenshots:

(Insert: Django To-Do App.png)

(Insert: .gitignore.png)

(Insert: requirements.txt.png)

(Insert: todo.png)

(Insert: manage.py.png)

Stage 2 – Manual Deploy on Localhost

After building the app, it was deployed manually on the local machine to verify functionality.

Highlights:

Activated virtual environment (venv)

Ran the app using python manage.py runserver

Verified task creation, completion, and deletion from UI

📷 Screenshots:

(Insert: venv and runserver.png)

(Insert: landing page.png)

(Insert: add-complete task.png)

Stage 3 – Docker Deploy on AWS EC2 Instance

The next step was to containerize the Django application and deploy it on an EC2 instance using Docker.

Highlights:

Wrote a custom Dockerfile

Built and ran Docker images on EC2

Verified app accessibility through EC2 public IP

📷 Screenshots:

(Insert: 1 Manual Deploy.png)

(Insert: 2 vi Dockerfile.png)

(Insert: 3 Docker Deploy.png)

(Insert: 8a69a1289607.png)

Stage 4 – Jenkins Deploy on EC2 Instance

Finally, CI/CD was implemented using Jenkins to automate the deployment process.

Highlights:

Configured Jenkins pipeline for continuous integration and delivery

Integrated with Docker and EC2 for automated build/deploy

Successful Jenkins build deployed updated app on server

📷 Screenshots:

(Insert: Jenkins Deploy.png)

Stage 5 – Additional / Supporting Images

These images support various parts of the project and can be placed appropriately throughout the README or in a separate screenshots section.

📷 Screenshots:

(Insert: 01-Project file tree.png)

(Insert: 02-Dockerfile.png)

(Insert: 03-Jenkins build success.png)

(Insert: 04-docker-ps.png)

(Insert: 05-App home page.png)

(Insert: 06-Django-Admin.png)

(Insert: 07-Github repo.png)

🧰 Tools & Technologies Used

Python 3

Django (Backend framework)

HTML / CSS (Frontend templates)

Docker (Containerization)

AWS EC2 (Hosting server)

Jenkins (CI/CD automation)

Git & GitHub (Version control)

⚙️ Setup & Installation
# Clone the repository
git clone https://github.com/yourusername/django-todo-app.git
cd django-todo-app

# Create and activate virtual environment
python3 -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the server
python manage.py runserver

🐳 Docker Deployment
# Build Docker image
docker build -t django-todo .

# Run the container
docker run -d -p 8000:8000 django-todo

⚡ Jenkins Automation Pipeline
# Sample Jenkins pipeline steps
git pull origin main
docker build -t django-todo .
docker stop todo || true
docker rm todo || true
docker run -d -p 8000:8000 --name todo django-todo

💡 Author

Your Name
GitHub Profile
