The following URL structure exists for this controller:
>api/Courses/{courseId}/Grades/{action}/{gradeId : optional}

The following calls are currently available for the **Grades controller**:

#### 1. GET: /api/Grades/All
* Description: Retrieves a list of all available Grades.
* Response Format: JSON of IEnumerable<[GradeModel](https://github.com/jGrader/APIs/wiki/Models#9-grademodel)>
* Permissions: CanSeeAllGrades

#### 2. GET: /api/Courses/{courseId : int}/Grades/All
* Description: Retrieves a list of all available Grades for this course.
* Response Format: JSON of IEnumerable<[GradeModel](https://github.com/jGrader/APIs/wiki/Models#9-grademodel)>
* Permissions: CanSeeGrades

#### 3. GET: /api/Courses/{courseId : int}/Grades/Get/{gradeId : int}
* Description: Retrieves the details of a particular Grade.
* Response Format: JSON of [GradeModel](https://github.com/jGrader/APIs/wiki/Models#9-grademodel)
* Permissions: CanSeeGrades

#### 4. POST: /api/Courses/{courseId}/Grades/Add?wholeTeam={true/false}
* Description: Add a new Grade.
* Response Format: HttpStatusCode
* Parameters: {grade} of type [GradeModel](https://github.com/jGrader/APIs/wiki/Models#9-grademodel) (JSON in the body of the message), {wholeTeam} of type bool
* Permissions: CanGrade

#### 5. PUT: /api/Courses/{courseId : int}/Grades/Update/{gradeId : int}?wholeTeam={true/false}
* Description: Update an existing Grade.
* Response Format: HttpStatusCode
* Parameters: {grade} of type [GradeModel](https://github.com/jGrader/APIs/wiki/Models#9-grademodel) (JSON in the body of the message), {wholeTeam} of type bool
* Permissions: CanUpdateGrade

#### 6. DELETE: /api/Courses/{courseId : int}/Grades/Delete/{gradeId : int}?wholeTeam={true/false}
* Description: Delete an existing Grade.
* Response Format: HttpStatusCode
* Parameters: {wholeTeam} of type bool
* Permissions: CanDeleteGrade