The following calls are currently available for the **CurrentUser controller**:

#### 1. GET: /api/CurrentUser/Courses
* Description: Retrieves a list of all courses the current logged in user is a member of.
* Response Format: JSON of IEnumerable<[Course](https://github.com/jGrader/APIs/wiki/Models#1-coursemodel)>
* Parameters: None
* Permissions: None

#### 2. GET: /api/CurrentUser/Submissions/{courseId}
* Description: Retrieves a list of all the submissions the current user has for the given course
* Response Format: JSON of [Submission](https://github.com/jGrader/APIs/wiki/Models#2=7-submissionmodel)
* Parameters: {courseId} of type int
* Permissions: None