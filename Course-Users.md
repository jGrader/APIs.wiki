The following URL structure exists for this controller:
> api/Courses/{courseId}/{controller}/{action}/{courseUserId : optional} 


The following calls are currently available for the **Courses Users controller**:

#### 1. GET: /api/CourseUsers/All
* Description: Retrieves a list of all existing enrollments in the database.
* Response Format: JSON of IEnumerable<[CourseUser](https://github.com/jGrader/APIs/wiki/Models#2-courseusermodel)>
* Parameters: None
* Permissions: CanSeeAllCourseUsers

#### 2. GET: /api/Courses/{courseId}/CourseUsers/All
* Description: Retrieves a list of all students enrolled in a certain course.
* Response Format: JSON of IEnumerable<[CourseUser](https://github.com/jGrader/APIs/wiki/Models#2-courseusermodel)>
* Parameters: {courseId} of type int
* Permissions: None

#### 3. GET: /api/Courses/{courseId}/CourseUsers/Get/{courseUserId}
* Description: Retrieves the details of a particular course enrollment.
* Response Format: JSON of [CourseUser](https://github.com/jGrader/APIs/wiki/Models#2-courseusermodel)
* Parameters: {courseId} of type int and {courseUserId} of type int
* Permissions: None

#### 4. POST: /api/Courses/{courseId}/CourseUsers/Add 
* Description: Add a new course.
* Response Format: JSON of the added [CourseUser](https://github.com/jGrader/APIs/wiki/Models#2-courseusermodel)
* Parameters: {courseId} of type int and {courseUser} of type [CourseUser](https://github.com/jGrader/APIs/wiki/Models#2-courseusermodel) (JSON in the body of the message)
* Permissions: CanAddEnrollment

#### 5. PUT: /api/Courses/{courseId}/CourseUsers/Update/{courseUserId}
* Description: Update an existing course enrollment.
* Response Format: JSON of the updated [CourseUser](https://github.com/jGrader/APIs/wiki/Models#2-courseusermodel)
* Parameters: {courseId} of type int and {courseId} of type int and {courseUserId} of type int and {courseUser} of type [CourseUser](https://github.com/jGrader/APIs/wiki/Models#2-courseusermodel)
* Permissions: CanUpdateEnrollment

#### 6. DELETE: /api/Courses/{courseId}/CourseUsers/Delete/{courseUserId}
* Description: Delete an existing course enrollment.
* Response Format: HttpStatusCode
* Parameters: {courseId} of type int and {courseUserId} of type int
* Permissions: CanDeleteEnrollment