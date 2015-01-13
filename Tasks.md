The following URL structure exists for this controller:
> api/Courses/{courseId}/Tasks/{action}/{taskId : optional}

The following calls are currently available for the **Tasks controller**:

#### 1. GET: /api/Tasks/All
* Description: Retrieves a list of all available tasks.
* Response Format: JSON of IEnumerable<[TaskModel](https://github.com/jGrader/APIs/wiki/Models#5-taskmodel)>
* Permissions: CanSeeAllTasks

#### 2. GET: /api/Courses/{courseId : int}/Tasks/All
* Description: Retrieves a list of all available tasks for a certain course.
* Response Format: JSON of IEnumerable<[TaskModel](https://github.com/jGrader/APIs/wiki/Models#5-taskmodel)>
* Permissions: CanSeeTasks

#### 3. GET: /api/Courses/{courseId : int}/Tasks/Get/{taskId : int}
* Description: Retrieves the details of a particular task.
* Response Format: JSON of [TaskModel](https://github.com/jGrader/APIs/wiki/Models#5-taskmodel)
* Permissions: CanSeeTasks

#### 4. GET: /api/Courses/{courseId : int}/Tasks/GetGradeComponent/{taskId : int}
* Description: Retrieves the [Grade Component](https://github.com/jGrader/APIs/wiki/Grade-Components) to which this task belongs.
* Response Format: JSON of [GradeComponentModel](https://github.com/jGrader/APIs/wiki/Models#4-gradecomponentmodel)
* Permissions: CanSeeGradedParts

#### 5. POST: /api/Courses/{courseId}/Tasks/Add 
* Description: Add a new task.
* Response Format: JSON of the added [TaskModel](https://github.com/jGrader/APIs/wiki/Models#5-taskmodel)
* Parameters: {task} of type [TaskModel](https://github.com/jGrader/APIs/wiki/Models#5-taskmodel) (JSON in the body of the message)
* Permissions: CanCreateTasks

#### 6. PUT: /api/Courses/{courseId : int}/Tasks/Update/{taskId : int}
* Description: Update an existing task.
* Response Format: JSON of the updated [TaskModel](https://github.com/jGrader/APIs/wiki/Models#5-taskmodel)
* Parameters: {task} of type [TaskModel](https://github.com/jGrader/APIs/wiki/Models#5-taskmodel) (JSON in the body of the message)
* Permissions: CanUpdateTasks

#### 7. DELETE: /api/Courses/{courseId : int}/Tasks/Delete/{taskId : int}
* Description: Delete an existing task.
* Response Format: HttpStatusCode
* Permissions: CanDeleteTasks