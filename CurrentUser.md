The following URL structure exists for this controller:
>api/CurrentUser/{action}/{courseId : optional}

The following calls are currently available for the **CurrentUser controller**:

#### 1. GET: /api/CurrentUser/Courses
* Description: Retrieves a list of all courses the current logged in user is a member of.
* Response Format: JSON of IEnumerable<[Course](https://github.com/jGrader/APIs/wiki/Models#1-coursemodel)>
* Permissions: None

#### 2. GET: /api/CurrentUser/Submissions/{courseId : int}
* Description: Retrieves a list of all the submissions the current user has for the given course
* Response Format: JSON of [SubmissionModel](https://github.com/jGrader/APIs/wiki/Models#2=7-submissionmodel)
* Permissions: None

#### 3. GET: /api/CurrentUser/Grades/{courseId : int}
* Description: Retrieves a list of all the grades the current user has for the given course
* Response Format: JSON of [GradeModel](https://github.com/jGrader/APIs/wiki/Models#2=9-grademodel)
* Permissions: None

#### 4. GET: /api/CurrentUser/CourseGrade/{courseId : int}?isPredicted = {true / false}
* Description: Returns either the predicted or the current grade of the current user for a specific course.
* Response Format: int
* Parameters: {isPredicted} of type bool
* Permissions: None