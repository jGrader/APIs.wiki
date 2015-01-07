The following calls are currently available for the **Tasks controller**:

#### 1. GET: /api/Tasks/All
* Description: Retrieves a list of all available tasks (rather useless).
* Response Format: JSON of IEnumerable<[TaskModel](https://github.com/jGrader/APIs/wiki/Models#5-taskmodel)>
* Parameters: None
* Permissions: None

#### 2. GET: /api/Tasks/Get/{taskId}
* Description: Retrieves the details of a particular task.
* Response Format: JSON of [TaskModel](https://github.com/jGrader/APIs/wiki/Models#5-taskmodel)
* Parameters: {taskId} of type int
* Permissions: None

#### 3. GET: /api/Tasks/GetGradeComponent/{taskId}
* Description: Retrieves the [Grade Component](https://github.com/jGrader/APIs/wiki/Grade-Components) to which this task belongs.
* Response Format: JSON of [GradeComponentModel](https://github.com/jGrader/APIs/wiki/Models#4-gradecomponentmodel)
* Parameters: {taskId} of type int
* Permissions: None

#### 4. GET: /api/Tasks/GetCourse/{taskId}
* Description: Retrieves the [Course](https://github.com/jGrader/APIs/wiki/Courses) to which this task belongs.
* Response Format: JSON of [CourseModel](https://github.com/jGrader/APIs/wiki/Models#1-coursemodel)
* Parameters: {taskId} of type int
* Permissions: None

#### 3. POST: /api/Courses/Add 
* Description: Add a new course.
* Response Format: JSON of the added [CourseModel](https://github.com/jGrader/APIs/wiki/Models#1-coursemodel)
* Parameters: {course} of type [CourseModel](https://github.com/jGrader/APIs/wiki/Models#1-coursemodel) (JSON in the body of the message)
* Permissions: CanCreateCourse

#### 4. PUT: /api/Courses/Update
* Description: Update an existing course.
* Response Format: HttpStatusCode
* Parameters: {courseId} of type int and {course} of type [CourseModel](https://github.com/jGrader/APIs/wiki/Models#1-coursemodel) (JSON in the body of the message)
* Permissions: CanUpdateCourse

#### 5. DELETE: /api/Courses/Delete/{courseId}
* Description: Delete an existing course.
* Response Format: HttpStatusCode
* Parameters: {courseId} of type int
* Permissions: CanDeleteCourse