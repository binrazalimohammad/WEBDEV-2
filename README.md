 Task Manager API

A RESTful Task Management API built using Symfony and API Platform, containerized with Docker. This project allows users to create, update, complete, and delete tasks through a structured API.



 Project Information

Project Folder Name: "task-manager-api"
Database Name: "task_manager_api"
API Base URL: "http://localhost/api"



 Requirements

Make sure you have the following installed on your system:

 Docker
 Docker Compose
 Git

 Setup Instructions

Follow the steps below to set up and run the project locally:


 Build and Start Docker Containers

docker-compose up -d 

Check if containers are running:

docker ps



 Configure Environment Variables

Make sure your ".env" file contains the correct database configuration:

DATABASE_URL="mysql://root:password@db:3308/task_manager_api"


 API Platform & Documentation

Once the containers are running, open your browser and go to:

http://localhost/api


This page displays the API documentation, available endpoints, request formats, and testing tools.

 API Endpoints

| Method | Endpoint             | Description            |
| ------ | -------------------- | ---------------------- |
| POST   | /tasks               | Create a new task      |
| PATCH  | /tasks/{id}          | Update a task          |
| PATCH  | /tasks/{id}/complete | Mark task as completed |
| DELETE | /tasks/{id}          | Delete a task          |

 Task Entity Fields

id – integer (auto-generated)
title – string
description – text
isCompleted – boolean (default: false)
createdAt – datetime (default: current timestamp)



 Video Demonstration Checklist

 Docker containers running
API documentation at /api
  POST, PATCH, DELETE operations shown









