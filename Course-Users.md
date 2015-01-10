The following calls are currently available for the **Courses Users controller**:

#### 1. GET: /api/Courses/{courseId}/CourseUsers/All
* Description: Retrieves a list of all course enrollments.
* Response Format: JSON of IEnumerable<[CourseUser](https://github.com/jGrader/APIs/wiki/Models#2-courseusermodel)>
* Parameters: None
* Permissions: None

#### 2. GET: /api/Courses/{courseId}/CourseUsers/Get/{courseUserId}
* Description: Retrieves the details of a particular course enrollment.
* Response Format: JSON of [CourseUser](https://github.com/jGrader/APIs/wiki/Models#2-courseusermodel)
* Parameters: {courseUserId} of type int
* Permissions: None

#### 3. POST: /api/Courses/{courseId}/CourseUsers/Add 
* Description: Add a new course.
* Response Format: JSON of the added [CourseUser](https://github.com/jGrader/APIs/wiki/Models#2-courseusermodel)
* Parameters: {courseUser} of type [CourseUser](https://github.com/jGrader/APIs/wiki/Models#2-courseusermodel) (JSON in the body of the message)
* Permissions: CanAddEnrollment

#### 4. PUT: /api/Courses/{courseId}/CourseUsers/Update/{courseUserId}
* Description: Update an existing course enrollment.
* Response Format: JSON of the updated [CourseUser](https://github.com/jGrader/APIs/wiki/Models#2-courseusermodel)
* Parameters: {courseUserId} of type int and {courseUser} of type [CourseUser](https://github.com/jGrader/APIs/wiki/Models#2-courseusermodel)
* Permissions: CanUpdateEnrollment

#### 5. DELETE: /api/Courses/{courseId}/CourseUsers/Delete/{courseId}
* Description: Delete an existing course enrollment.
* Response Format: HttpStatusCode
* Parameters: {courseUserId} of type int
* Permissions: CanDeleteEnrollment