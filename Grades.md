The following URL structure exists for this controller:
>api/Courses/{courseId}/Grades/{action}/{gradeId : optional}

The following calls are currently available for the **Grades controller**:

#### 1. GET: /api/Grades/All
* Description: Retrieves a list of all available Grades.
* Response Format: JSON of IEnumerable<[GradeModel](https://github.com/jGrader/APIs/wiki/Models#6-Grademodel)>
* Parameters: None
* Permissions: CanSeeAllGrades

#### 2. GET: /api/Courses/{courseId}/Grades/All
* Description: Retrieves a list of all available Grades for this course.
* Response Format: JSON of IEnumerable<[GradeModel](https://github.com/jGrader/APIs/wiki/Models#6-Grademodel)>
* Parameters: {courseId} of type int
* Permissions: CanSeeGrades

#### 3. GET: /api/Courses/{courseId}/Grades/Get/{GradeId}
* Description: Retrieves the details of a particular Grade.
* Response Format: JSON of [GradeModel](https://github.com/jGrader/APIs/wiki/Models#6-Grademodel)
* Parameters: {courseId} of type int and {GradeId} of type int
* Permissions: CanSeeGrades

#### 4. GET: /api/Courses/{courseId}/Grades/GetTask/{GradeId} 
* Description: Retrieves the details of the Task to which a particular Grade belongs to.
* Response Format: JSON of [TaskModel](https://github.com/jGrader/APIs/wiki/Models#5-taskmodel)
* Parameters: {courseId} of type int and {GradeId} of type int
* Permissions: CanSeeTasks

#### 5. POST: /api/Courses/{courseId}/Grades/Add 
* Description: Add a new Grade.
* Response Format: JSON of the added [GradeModel](https://github.com/jGrader/APIs/wiki/Models#6-Grademodel)
* Parameters: {courseId} of type int and {Grade} of type [GradeModel](https://github.com/jGrader/APIs/wiki/Models#6-Grademodel) (JSON in the body of the message)
* Permissions: CanCreateGrades

#### 6. PUT: /api/Courses/{courseId}/Grades/Update/{GradeId}
* Description: Update an existing Grade.
* Response Format: JSON of the updated [GradeModel](https://github.com/jGrader/APIs/wiki/Models#6-Grademodel)
* Parameters: {courseId} of type int and {GradeId} of type int and {Grade} of type [GradeModel](https://github.com/jGrader/APIs/wiki/Models#6-Grademodel) (JSON in the body of the message)
* Permissions: CanUpdateGrades

#### 7. DELETE: /api/Courses/{courseId}/Grades/Delete/{GradeId}
* Description: Delete an existing Grade.
* Response Format: HttpStatusCode
* Parameters: {courseId} of type int and {GradeId} of type int
* Permissions: CanDeleteGrades
