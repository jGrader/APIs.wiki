The following calls are currently available for the **Submissions controller**:

#### 1. GET: /api/Submissions/All
* Description: Retrieves a list of all available submissions (rather useless).
* Response Format: JSON of IEnumerable<[SubmissionModel](https://github.com/jGrader/APIs/wiki/Models#7-submissionmodel)>
* Parameters: None
* Permissions: None

#### 2. GET: /api/Courses/Get/{courseId}
* Description: Retrieves the details of a particular course.
* Response Format: JSON of [CourseModel](https://github.com/jGrader/APIs/wiki/Models#1-coursemodel)
* Parameters: {courseId} of type int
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