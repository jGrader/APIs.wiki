The following calls are currently available for the **Tasks controller**:

#### 1. GET: /api/Tasks/All
* Description: Retrieves a list of all available tasks (rather useless).
* Response Format: JSON of IEnumerable<[TaskModel](https://github.com/jGrader/APIs/wiki/Models#5-taskmodel)>
* Parameters: None
* Permissions: None

#### 2. GET: /api/Courses/{courseId}/Tasks/Get/{taskId}
* Description: Retrieves the details of a particular task.
* Response Format: JSON of [TaskModel](https://github.com/jGrader/APIs/wiki/Models#5-taskmodel)
* Parameters: {taskId} of type int
* Permissions: None

#### 3. GET: /api/Courses/{courseId}/Tasks/GetGradeComponent/{taskId}
* Description: Retrieves the [Grade Component](https://github.com/jGrader/APIs/wiki/Grade-Components) to which this task belongs.
* Response Format: JSON of [GradeComponentModel](https://github.com/jGrader/APIs/wiki/Models#4-gradecomponentmodel)
* Parameters: {taskId} of type int
* Permissions: None

#### 4. GET: /api/Courses/{courseId}/Tasks/GetCourse/{taskId}
* Description: Retrieves the [Course](https://github.com/jGrader/APIs/wiki/Courses) to which this task belongs.
* Response Format: JSON of [CourseModel](https://github.com/jGrader/APIs/wiki/Models#1-coursemodel)
* Parameters: {taskId} of type int
* Permissions: None

#### 5. POST: /api/Courses/{courseId}/Tasks/Add 
* Description: Add a new task.
* Response Format: JSON of the added [TaskModel](https://github.com/jGrader/APIs/wiki/Models#5-taskmodel)
* Parameters: {task} of type [TaskModel](https://github.com/jGrader/APIs/wiki/Models#5-taskmodel) (JSON in the body of the message)
* Permissions: CanCreateTasks

#### 4. PUT: /api/Courses/{courseId}/Tasks/Update/{taskId}
* Description: Update an existing task.
* Response Format: JSON of the updated [TaskModel](https://github.com/jGrader/APIs/wiki/Models#5-taskmodel)
* Parameters: {taskId} of type int and {task} of type [TaskModel](https://github.com/jGrader/APIs/wiki/Models#5-taskmodel) (JSON in the body of the message)
* Permissions: CanUpdateTasks

#### 5. DELETE: /api/Courses/{courseId}/Tasks/Delete/{taskId}
* Description: Delete an existing task.
* Response Format: HttpStatusCode
* Parameters: {taskId} of type int
* Permissions: CanDeleteTasks