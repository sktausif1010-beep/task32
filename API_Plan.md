# API Plan for To-Do List App

## Introduction
This document contains the APIs needed for the To-Do List application. These APIs will be used for performing different operations on tasks.

The APIs are planned using REST API methods like POST, GET, PUT and DELETE.

## 1. Add Task

### API Endpoint
POST /api/tasks

### Purpose
This API is used to add a new task to the To-Do List.

### Request Body
json
{
  "title": "Complete assignment",
  "description": "Finish the API task"
}

### Expected Response
json
{
  "id": 1,
  "title": "Complete assignment",
  "description": "Finish the API task",
  "completed": false
}

### Unique Identifier
Each new task will get a unique ID. For example, the first task can have ID 1 and the next task can have ID 2.

### Reason

I used the POST method because a new task is being created. The title and description of the task will be sent in the request body.


## 2. Get All Tasks

### API Endpoint

GET /api/tasks

### Purpose
This API is used to get all the tasks from the To-Do List.

### Request Body
No request body is required.

### Expected Response
json
[
  {
    "id": 1,
    "title": "Complete assignment",
    "description": "Finish the API task",
    "completed": false
  },
  {
    "id": 2,
    "title": "Study Node.js",
    "description": "Practice Express.js",
    "completed": true
  }
]

### Reason

I used the GET method because this API is only used to get the tasks. The frontend can use this API to show all the tasks to the user.

## 3. Get a Single Task

### API Endpoint

GET /api/tasks/:id

### Purpose
This API is used to get the details of one particular task.

For example:
GET /api/tasks/1

### Request Body

No request body is required.
### Expected Response

json
{
  "id": 1,
  "title": "Complete assignment",
  "description": "Finish the API task",
  "completed": false
}

### Reason

I used the GET method because we are getting information. The task ID is given in the URL so that the API knows which task we want to get.


## 4. Update Task

### API Endpoint

PUT /api/tasks/:id

### Purpose
This API is used to update an existing task.
For example:
PUT /api/tasks/1

### Request Body
json
{
  "title": "Complete Express.js assignment",
  "description": "Finish the API planning task"
}

### Expected Response
json
{
  "id": 1,
  "title": "Complete Express.js assignment",
  "description": "Finish the API planning task",
  "completed": false
}

### Reason

I used the PUT method because an existing task is being updated. The ID in the URL is used to find the task that needs to be changed.

## 5. Delete Task

### API Endpoint
DELETE /api/tasks/:id

### Purpose
This API is used to delete a task from the To-Do List.
For example: DELETE /api/tasks/1

### Request Body
No request body is required.

### Expected Response
json
{
  "message": "Task deleted successfully"
}

### Reason

I used the DELETE method because the purpose of this API is to remove a task. The task ID is used to identify which task should be deleted.

## CRUD Operations Overview
These APIs together perform the main CRUD operations of the To-Do List app.

* Create: POST /api/tasks is used to add a new task.
* Read: GET /api/tasks and GET /api/tasks/:id are used to get tasks.
* Update: PUT /api/tasks/:id is used to update a task.
* Delete: DELETE /api/tasks/:id is used to delete a task.

So, these APIs cover the basic operations that are required for the To-Do List application.

## Possible Challenges
While implementing these APIs, some problems may occur.

* We need to make sure every task gets a unique ID.
* The task title should be checked before adding a new task.
* We need to handle the case when a task ID does not exist.
* The API should return a proper response when something goes wrong.
* The frontend and backend should use the correct API endpoint and request data.
