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

#### 3. POST: /api/Users/Add 
* Description: Add a new user (not really needed because the user is added automatically when (s)he first logs in).
* Response Format: JSON of the added [UserModel](https://github.com/jGrader/APIs/wiki/Models#3-usermodel)
* Parameters: {user} of type [UserModel](https://github.com/jGrader/APIs/wiki/Models#3-usermodel) (JSON in the body of the message)
* Permissions: None

#### 4. PUT: /api/Users/Update
* Description: Update an existing user.
* Response Format: HttpStatusCode
* Parameters: {userId} of type int and {user} of type [UserModel](https://github.com/jGrader/APIs/wiki/Models#3-usermodel) (JSON in the body of the message)
* Permissions: None

#### 5. DELETE: /api/Users/Delete/{userId}
* Description: Delete an existing user.
* Response Format: HttpStatusCode
* Parameters: {userId} of type int
* Permissions: None