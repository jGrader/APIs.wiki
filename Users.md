The following URL structure exists for this controller:
> api/Users/{action}/{userId : optional}

The following calls are currently available for the **Users controller**:

#### 1. GET: /api/Users/All
* Description: Gets a list of all users in the database.
* Response Format: JSON of IEnumerable<[UserModel](https://github.com/jGrader/APIs/wiki/Models#3-usermodel)>
* Permission: CanSeeAllUsers

#### 2. POST: /api/Users/Login
* Description: Dummy route to trigger the [Authentication handler](https://github.com/jGrader/APIs/wiki/Authentication).
* Response Format: NoContent StatusCode
* Permission: None

#### 3. DELETE: /api/Users/Delete/{userId : int}
* Description: Delete an existing user.
* Response Format: HttpStatusCode
* Permissions: CanDeleteUser

#### 4. POST: /api/Users/Logout
* Description: Log the current user out of the system.
* Response Format: OK if successful, InternalServerError if not.
* Permissions: None