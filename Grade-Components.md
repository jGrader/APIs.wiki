The following calls are currently available for the **GradeComponents controller**:

#### 1. GET: /api/Courses/{courseId}/GradeComponents/All
* Description: Retrieves a list of all existing grade components (rather useless).
* Response Format: JSON of IEnumerable<[GradeComponentModel](https://github.com/jGrader/APIs/wiki/Models#4-gradecomponentmodel)>
* Parameters: None
* Permissions: None

#### 2. GET: /api/Courses/{courseId}/GradeComponents/Get/{gradeComponentId}
* Description: Retrieves the details of a particular Grade Component.
* Response Format: JSON of [GradeComponentModel](https://github.com/jGrader/APIs/wiki/Models#4-gradecomponentmodel)
* Parameters: {gradeComponentId} of type int
* Permissions: CanSeeGrades

#### 3. GET: /api/Courses/{courseId}/GradeComponents/GetCourse/{gradeComponentId}
* Description: Retrieves the details of the course to which a particular Grade Component belongs.
* Response Format: JSON of [CourseModel](https://github.com/jGrader/APIs/wiki/Models#1-coursemodel)
* Parameters: {gradeComponentId} of type int
* Permissions: CanSeeGrades

#### 4. GET: /api/Courses/{courseId}/GradeComponents/GetForCourse/{courseId}
* Description: Retrieves all the Grade Components which belong to a certain course
* Response Format: JSON of IEnumerable<[GradeComponentModel](https://github.com/jGrader/APIs/wiki/Models#4-gradecomponentmodel)>
* Parameters: {courseId} of type int
* Permissions: CanSeeGrades

#### 5. POST: /api/Courses/{courseId}/GradeComponents/Add 
* Description: Add a new Grade Component.
* Response Format: JSON of the added [GradeComponentModel](https://github.com/jGrader/APIs/wiki/Models#4-gradecomponentmodel)
* Parameters: {gradeComponent} of type [GradeComponentModel](https://github.com/jGrader/APIs/wiki/Models#4-gradecomponentmodel) (JSON in the body of the message)
* Permissions: CanCreateGradedPart

#### 6. PUT: /api/Courses/{courseId}/GradeComponents/Update/{gradeComponentId}
* Description: Update an existing Grade Component.
* Response Format: JSON of the updated [GradeComponentModel](https://github.com/jGrader/APIs/wiki/Models#4-gradecomponentmodel)
* Parameters: {gradeComponentId} of type int and {gradeComponent} of type [GradeComponentModel](https://github.com/jGrader/APIs/wiki/Models#4-gradecomponentmodel) (JSON in the body of the message)
* Permissions: CanUpdateGradedPart

#### 7. DELETE: /api/Courses/{courseId}/GradeComponents/Delete/{gradeComponentId}
* Description: Delete an existing Grade Component.
* Response Format: HttpStatusCode
* Parameters: {gradeComponentId} of type int
* Permissions: CanDeleteGradedPart