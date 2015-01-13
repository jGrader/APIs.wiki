The following URL structure exists for this controller:
>api/Courses/{courseId : int}/Files/{action}/{fileId : optional}

The following calls are currently available for the **Entities controller**:

#### 1. GET: /api/Files/All
* Description: Retrieves a list of all available files.
* Response Format: JSON of IEnumerable<[FileModel](https://github.com/jGrader/APIs/wiki/Models#8-filemodel)>
* Permissions: CanSeeAllFiles

#### 2. GET: /api/Courses/{courseId : int}/Files/All
* Description: Retrieves a list of all available files for this course.
* Response Format: JSON of IEnumerable<[FileModel](https://github.com/jGrader/APIs/wiki/Models#8-filemodel)>
* Permissions: CanSeeFiles

#### 3. GET: /api/Courses/{courseId : int}/Files/Get/{fileId : int}
* Description: Retrieves the details of a particular file.
* Response Format: JSON of [FileModel](https://github.com/jGrader/APIs/wiki/Models#8-filemodel)
* Permissions: CanSeeFiles

#### 4. GET: /api/Courses/{courseId}/Entities/GetTask/{entityId} 
* Description: Retrieves the details of the Task to which a particular entity belongs to.
* Response Format: JSON of [TaskModel](https://github.com/jGrader/APIs/wiki/Models#5-taskmodel)
* Parameters: {courseId} of type int and {entityId} of type int
* Permissions: CanSeeTasks

#### 5. POST: /api/Courses/{courseId}/Entities/Add 
* Description: Add a new entity.
* Response Format: JSON of the added [EntityModel](https://github.com/jGrader/APIs/wiki/Models#6-entitymodel)
* Parameters: {courseId} of type int and {entity} of type [EntityModel](https://github.com/jGrader/APIs/wiki/Models#6-entitymodel) (JSON in the body of the message)
* Permissions: CanCreateEntities

#### 6. PUT: /api/Courses/{courseId}/Entities/Update/{entityId}
* Description: Update an existing entity.
* Response Format: JSON of the updated [EntityModel](https://github.com/jGrader/APIs/wiki/Models#6-entitymodel)
* Parameters: {courseId} of type int and {entityId} of type int and {entity} of type [EntityModel](https://github.com/jGrader/APIs/wiki/Models#6-entitymodel) (JSON in the body of the message)
* Permissions: CanUpdateEntities

#### 7. DELETE: /api/Courses/{courseId}/Entities/Delete/{entityId}
* Description: Delete an existing entity.
* Response Format: HttpStatusCode
* Parameters: {courseId} of type int and {entityId} of type int
* Permissions: CanDeleteEntities