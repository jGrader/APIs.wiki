The following URL structure exists for this controller:
>api/Courses/{courseId}/Excuses/{action}/{excuseId : optional}
>api/Courses/{courseId}/Excuses/{action}/{userId : int}

The following calls are currently available for the **Excuses controller**:

#### 1. GET: /api/Excuses/All
* Description: Retrieves a list of all available Excuses.
* Response Format: JSON of IEnumerable<[ExcuseModel](https://github.com/jGrader/APIs/wiki/Models#12-excusemodel)>
* Permissions: CanSeeAllExcuses

#### 2. GET: /api/Courses/{courseId : int}/Excuses/All
* Description: Retrieves a list of all available Excuses for this course.
* Response Format: JSON of IEnumerable<[ExcuseModel](https://github.com/jGrader/APIs/wiki/Models#12-excusemodel)>
* Permissions: CanGrantExcuses

#### 3. POST: /api/Courses/{courseId : int}/Excuses/Add/{userId : int}
* Description: Add a excuse for a certain user / team for a certain course. This does NOT update the ExcuseNumber property of [CourseUserModel](https://github.com/jGrader/APIs/wiki/Models#2-courseusermodel) (JSON in the body of the message)
* Response Format: HttpStatusCode
* Parameters: {extension} of type [ExcuseModel](https://github.com/jGrader/APIs/wiki/Models#12-excusemodel) (JSON in the body of the message)
* Permissions: CanGrantExcuses

#### 4. PUT: /api/Courses/{courseId : int}/Excuses/Update/{excuseId : int}
* Description: Update an existing excuse for a certain user / team.
* Response Format: HttpStatusCode
* Parameters: {extension} of type [ExcuseModel](https://github.com/jGrader/APIs/wiki/Models#12-excusemodel) (JSON in the body of the message)
* Permissions: CanGrantExcuses

#### 5. DELETE: /api/Courses/{courseId : int}/Excuses/Delete/{excuseId : int}
* Description: Delete an existing excuse for a certain user / team.
* Response Format: HttpStatusCode
* Permissions: CanGrantExcuses