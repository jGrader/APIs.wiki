The following URL structure exists for this controller:
> api/Users/{action}/{userId : optional}

The following calls are currently available for the **Users controller**:

#### 1. POST: /api/Users/Authentication
* Description: Dummy route to trigger the [Authentication handler](https://github.com/jGrader/APIs/wiki/Authentication).
* Response Format: NoContent StatusCode
* Parameters: None
* Permission: None

#### 2. GET: /api/Users/Courses
* Description: Gets the courses for which the current user is enrolled.
* Response Format: JSON of IEnumerable<[CourseModel](https://github.com/jGrader/APIs/wiki/Models#1-coursemodel)>
* Parameters: None
* Permission: None

#### 3. DELETE: /api/Users/Delete/{userId}
* Description: Delete an existing user.
* Response Format: HttpStatusCode
* Parameters: {userId} of type int
* Permissions: CanDeleteUser (reserved for SuperUsers)