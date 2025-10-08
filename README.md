# Django To-Do App

📌 **Project Overview**

This project is a Django-based To-Do application that allows users to create, complete, and delete tasks efficiently.
It was developed, containerized, and deployed through multiple stages — demonstrating skills in **Django, Docker, Jenkins, AWS EC2, and Python 3**.

---

📌 **Project Description**

**Objective**

- Develop a To-Do web application using Django and Python 3.
- Deploy the app manually on localhost to verify functionality.
- Containerize the application using Docker for portability.
- Deploy the Dockerized app on an AWS EC2 instance.
- Automate deployment with Jenkins as part of a CI/CD pipeline.

📌 **Tools & Technologies Used**

- **Django Application**: Core web app handling CRUD operations for tasks.
- **Python 3 Environment**: Primary programming and runtime environment.
- **Docker**: Used for building and running containerized versions of the app.
- **AWS EC2**: Hosting environment for both Docker and Jenkins deployments.
- **Jenkins**: Automates build, test, and deploy steps in a CI/CD pipeline.
- **Git & GitHub**: Version control and repository hosting.

---
📌 **Application Flow**

🧩 **Stage 1 – Django To-Do App Build**

**Highlights:**
- Built using Django framework and Python 3.
- Created manage.py, app folders, templates, and database setup.
- Added dependencies to requirements.txt.
- Ignored unnecessary files using .gitignore.
📷 **Screenshots:**
<img width="1117" height="533" alt="Django To Do App" src="https://github.com/user-attachments/assets/af0db6ea-10d6-410e-ae3d-1acda4cd468b" />
<img width="1008" height="862" alt="gitignore" src="https://github.com/user-attachments/assets/886f7261-4611-4585-8d0d-6d11fc4f245c" />
<img width="696" height="307" alt="requirements txt" src="https://github.com/user-attachments/assets/3cc95dce-8417-41b5-8709-c4c7faaaf162" />
<img width="947" height="497" alt="todo" src="https://github.com/user-attachments/assets/873b4067-1bed-43cc-b8b6-246cc53d3b69" />
<img width="1502" height="762" alt="manage py" src="https://github.com/user-attachments/assets/dc4c05da-0689-4466-9acf-5fd2a0574e34" />

⚙️ **Stage 2 – Manual Deploy on Localhost**

**Highlights:**
- Activated virtual environment and ran Django server locally.
- Verified CRUD functionality of To-Do items.
- Ensured smooth UI and backend interaction.
📷 **Screenshots:**
<img width="1918" height="1020" alt="venv and runserver" src="https://github.com/user-attachments/assets/6637af70-d3bf-4e99-a9e8-06752d2e366c" />
<img width="1915" height="967" alt="landing page" src="https://github.com/user-attachments/assets/6212dc59-ff6d-4045-b84c-aa90232528a4" />
<img width="1552" height="538" alt="add-complete task" src="https://github.com/user-attachments/assets/aacdf7e1-3ddd-4958-ae9d-887bca71cd63" />

🐳 **Stage 3 – Docker Deploy on AWS EC2 Instance**

**Highlights:**
- Created a Dockerfile for the Django project.
- Built and ran Docker images on AWS EC2 instance.
- Verified that the app runs via EC2 public IP in the browser.

📷 **Screenshots:**
<img width="1918" height="1078" alt="1 Manual Deploy" src="https://github.com/user-attachments/assets/61454752-883e-4153-a56e-7c0ff15beaee" />
<img width="767" height="247" alt="2 vi Dockerfile" src="https://github.com/user-attachments/assets/2bfc1ea3-f49f-4910-a49e-b790d8527954" />
<img width="1918" height="1017" alt="3 Docker deploy" src="https://github.com/user-attachments/assets/5a4bf7a8-875f-4efc-b74c-b2e106bfc203" />
<img width="1335" height="127" alt="docker ps" src="https://github.com/user-attachments/assets/33c597f4-36de-4f22-87a1-6fc6c32e3493" />

⚡ **Stage 4 – Jenkins Deploy on EC2 Instance**

**Highlights:**
- Installed and configured Jenkins on EC2.
- Set up Jenkins job to pull code, build Docker image, and deploy automatically.
- Achieved successful build and verified running container.
**📷 Screenshots:**
<img width="1918" height="1013" alt="Jenkins Deploy" src="https://github.com/user-attachments/assets/bb9f1fde-f145-4ca1-9bfd-eeaa6eb373b2" />

**Supporting Images:**
These images support and illustrate different stages of the project.
<img width="812" height="351" alt="01-Project file tree" src="https://github.com/user-attachments/assets/a0deb190-80c4-45b8-8eb1-242037bee9ea" />
<img width="767" height="247" alt="02-Dockerfile" src="https://github.com/user-attachments/assets/4239548d-e7e5-4332-a6be-2bd357529a62" />
<img width="1918" height="1016" alt="03-Jenkins build success" src="https://github.com/user-attachments/assets/6d7dcfdc-9ca1-4834-9e92-15f30acfbc05" />
<img width="1415" height="246" alt="04-docker-ps" src="https://github.com/user-attachments/assets/f515fc06-22db-4ff7-b468-40453222a69e" />
<img width="1918" height="1013" alt="05-App home page" src="https://github.com/user-attachments/assets/db4fd5ca-4142-482c-81ab-9337c76a6de8" />
<img width="1918" height="971" alt="06-Django-Admin" src="https://github.com/user-attachments/assets/a74d3377-693b-4a9f-aefe-28dce5e3549c" />
<img width="1918" height="1001" alt="07-Github repo " src="https://github.com/user-attachments/assets/fe058858-8e6e-4d95-94d8-5c7af0aa339a" />

---

📌 **Deployment Workflow**

**1. Local Deployment**
# Activate environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run the Django server
python manage.py runserver

**2. Docker Deployment**
# Build Docker image
docker build -t django-todo .

# Run container
docker run -d -p 8000:8000 django-todo

**3. Jenkins Deployment**
# Jenkins pipeline sample
git pull origin main
docker build -t django-todo .
docker stop todo || true
docker rm todo || true
docker run -d -p 8000:8000 --name todo django-todo

---

📌 **Architecture Flow**
<img width="1302" height="567" alt="Flowchart" src="https://github.com/user-attachments/assets/67880244-fe3a-49d7-a2b9-a0c16d277367" />

📌 **Author**
**Rohan Nannware**
https://github.com/RohanRN18
