The following calls are currently available for the **GradeComponents controller**:

#### 1. GET: /api/GradeComponents/All
* Description: Retrieves a list of all existing grade components (rather useless).
* Response Format: JSON of IEnumerable<[GradeComponentModel](https://github.com/jGrader/APIs/wiki/Models#4-gradecomponentmodel)>
* Parameters: None
* Permissions: None

#### 2. GET: /api/GradeComponents/Get/{gradeComponentId}
* Description: Retrieves the details of a particular Grade Component.
* Response Format: JSON of [GradeComponentModel](https://github.com/jGrader/APIs/wiki/Models#4-gradecomponentmodel)
* Parameters: {gradeComponentId} of type int
* Permissions: CanSeeGrades

#### 3. GET: /api/GradeComponents/GetCourse/{gradeComponentId}
* Description: Retrieves the details of the course to which a particular Grade Component belongs.
* Response Format: JSON of [CourseModel](https://github.com/jGrader/APIs/wiki/Models#1-coursemodel)
* Parameters: {gradeComponentId} of type int
* Permissions: None

#### 4. GET: /api/GradeComponents/GetForCourse/{courseId}
* Description: Retrieves all the Grade Components which belong to a certain course
* Response Format: JSON of IEnumerable<[GradeComponentModel](https://github.com/jGrader/APIs/wiki/Models#4-gradecomponentmodel)>
* Parameters: {courseId} of type int
* Permissions: None

#### 3. POST: /api/GradeComponents/Add 
* Description: Add a new course.
* Response Format: JSON of the added [CourseModel](https://github.com/jGrader/APIs/wiki/Models#1-coursemodel)
* Parameters: {course} of type [CourseModel](https://github.com/jGrader/APIs/wiki/Models#1-coursemodel) (JSON in the body of the message)
* Permissions: CanCreateCourse

#### 4. PUT: /api/GradeComponents/Update
* Description: Update an existing course.
* Response Format: HttpStatusCode
* Parameters: {courseId} of type int and {course} of type [CourseModel](https://github.com/jGrader/APIs/wiki/Models#1-coursemodel) (JSON in the body of the message)
* Permissions: CanUpdateCourse

#### 5. DELETE: /api/GradeComponents/Delete/{courseId}
* Description: Delete an existing course.
* Response Format: HttpStatusCode
* Parameters: {courseId} of type int
* Permissions: CanDeleteCourse