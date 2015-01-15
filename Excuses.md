The following URL structure exists for this controller:
>api/Courses/{courseId}/Excuses/{action}/{excuseId : optional}

The following calls are currently available for the **Excuses controller**:

#### 1. GET: /api/Excuses/All
* Description: Retrieves a list of all available Excuses.
* Response Format: JSON of IEnumerable<[ExcuseModel](https://github.com/jGrader/APIs/wiki/Models#12-excusemodel)>
* Permissions: CanSeeAllExcuses

#### 2. GET: /api/Courses/{courseId : int}/Excuses/All
* Description: Retrieves a list of all available Excuses for this course.
* Response Format: JSON of IEnumerable<[ExcuseModel](https://github.com/jGrader/APIs/wiki/Models#12-excusemodel)>
* Permissions: CanGrantExcuses

#### 3. POST: /api/Courses/{courseId : int}/Excuses/Add 
* Description: Add a new request for an extension.
* Response Format: JSON of the added [ExcuseModel](https://github.com/jGrader/APIs/wiki/Models#12-excusemodel)
* Parameters: {extension} of type [ExcuseModel](https://github.com/jGrader/APIs/wiki/Models#12-excusemodel) (JSON in the body of the message)
* Permissions: None

#### 4. PUT: /api/Courses/{courseId : int}/Excuses/Update/{excuseId : int}
* Description: Update an existing extension.
* Response Format: JSON of the updated [ExcuseModel](https://github.com/jGrader/APIs/wiki/Models#12-excusemodel)
* Parameters: {extension} of type [ExcuseModel](https://github.com/jGrader/APIs/wiki/Models#12-excusemodel) (JSON in the body of the message)
* Permissions: CanGrantExcuses

#### 5. DELETE: /api/Courses/{courseId : int}/Excuses/Delete/{excuseId : int}
* Description: Delete an existing extension.
* Response Format: HttpStatusCode
* Permissions: CanGrantExcuses