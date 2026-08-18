# API Plan for To-Do List App

## 1. Add Task
  Method: POST   
  Endpoint:  /api/tasks   

Purpose: Add a new task.
Request Body:
json
{
  "title": "Complete assignment",
  "description": "Finish API task"
}
         
Response: 
json
{
  "id": 1,
  "title": "Complete assignment",
  "description": "Finish API task",
  "completed": false
}
         
Status Codes:  
* 201    - Task created
* 400    - Invalid data

Reason:   POST is used because we are creating a new task.

## 2. Get All Tasks

  Method: GET   
  Endpoint: /api/tasks   
  Purpose: Get all tasks.
  Response:  
json
[
  {
    "id": 1,
    "title": "Complete assignment",
    "description": "Finish API task",
    "completed": false
  }
]
         

Status Code:  

200 - Tasks received successfully

Reason:GET is used to get data from the server.

## 3. Get One Task
  Method: GET   
  Endpoint: /api/tasks/:id   
  Purpose: Get one task using its ID.
  Example:/api/tasks/1   
  Response:  
json
{
  "id": 1,
  "title": "Complete assignment",
  "description": "Finish API task",
  "completed": false
}
         
Status Codes:  
200    - Task found
404    - Task not found
Reason:   The ID tells the server which task we want.

## 4. Update Task
  Method: PUT   
  Endpoint:/api/tasks/:id   
  Purpose:Update an existing task.
Request Body:  

json
{
  "title": "Complete Express assignment",
  "description": "Finish the API work"
}

Response:  
json
{
  "id": 1,
  "title": "Complete Express assignment",
  "description": "Finish the API work",
  "completed": false
}
  Status Codes:  

* 200    - Task updated
* 400    - Invalid data
* 404    - Task not found

Reason:PUT is used to change an existing task.

## 5. Delete Task

  Method:DELETE   
  Endpoint: /api/tasks/:id   
  Purpose: Delete a task.
  Example: /api/tasks/1   

  Response:
json
{
  "message": "Task deleted successfully"
}
         
  Status Codes:  
* 200    - Task deleted
* 404    - Task not found
  Reason: DELETE is used to remove a task.

## 6. Unique ID
I will use an auto-increment ID for tasks.

Example:

 text
Task 1 -> ID 1
Task 2 -> ID 2
Task 3 -> ID 3
         

The database will automatically give the next ID when a new task is added.

This ID will be used for updating, finding and deleting a particular task.

## 7. Error Responses
If the task is not found:
json
{
  "message": "Task not found"
}
         
Status code: 404   
If required data is missing:

json
{
  "message": "Title is required"
}
         
Status code:    400   
If there is a server problem:

json
{
  "message": "Internal server error"
}
         

Status code:500   

## 8. CRUD

| Operation | Method | Endpoint             |
| --------- | ------ | ----------------     |
| Create    | POST   |    /api/tasks        |
| Read all  | GET    |    /api/tasks        |
| Read one  | GET    |    /api/tasks/:id    |
| Update    | PUT    |    /api/tasks/:id    |
| Delete    | DELETE |    /api/tasks/:id    |


## 9. Optional Features

*   Mark task complete:      PATCH /api/tasks/:id/status   
*   Filter tasks:      GET /api/tasks?completed=true   
*   Search tasks:      GET /api/tasks?search=assignment   

These can be added later if needed.

## 10. What I Learned

I understood that different HTTP methods are used for different operations. POST is for creating, GET is for getting, PUT is for updating and DELETE is for removing data.

I also understood how IDs are used to identify individual tasks and how status codes tell us whether an API request was successful or had an error.
>>>>>>> 0a24e4b (Update project files)
