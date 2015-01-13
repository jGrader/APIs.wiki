The following URL structure exists for this controller:
> api/Courses/{action}/{courseId : optional}

The following calls are currently available for the **Courses controller**:

#### 1. GET: /api/Courses/All
* Description: Retrieves a list of all available courses.
* Response Format: JSON of IEnumerable<[CourseModel](https://github.com/jGrader/APIs/wiki/Models#1-coursemodel)>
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

#### 4. PUT: /api/Courses/Update/{courseId}
* Description: Update an existing course.
* Response Format: JSON of the updated [CourseModel](https://github.com/jGrader/APIs/wiki/Models#1-coursemodel)
* Parameters: {courseId} of type int and {course} of type [CourseModel](https://github.com/jGrader/APIs/wiki/Models#1-coursemodel) (JSON in the body of the message)
* Permissions: CanUpdateCourse

#### 5. DELETE: /api/Courses/Delete/{courseId}
* Description: Delete an existing course.
* Response Format: HttpStatusCode
* Parameters: {courseId} of type int
* Permissions: CanDeleteCourse