The following calls are currently available for the **Courses controller**:

#### 1. GET: /api/Courses/All
* Description: Retrieves a list of all available courses.
* Format: JSON of IEnumerable<CourseModel>
* Parameters: None
* Permissions: None

#### 2. GET: /api/Courses/Get/{courseId}
* Description: Retrieves the details of a particular course.
* Format: JSON of CourseModel
* Parameters: {courseId} of type int
* Permissions: None

#### 3. POST: /api/Courses/Add 
#### 4. PUT: /api/Courses/Update
#### 5. DELETE: /api/Courses/Delete/{courseId}