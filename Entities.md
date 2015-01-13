The following URL structure exists for this controller:
>api/Courses/{courseId}/Entities/{action}/{entityId : optional}

The following calls are currently available for the **Entities controller**:

#### 1. GET: /api/Entities/All
* Description: Retrieves a list of all available entities.
* Response Format: JSON of IEnumerable<[EntityModel](https://github.com/jGrader/APIs/wiki/Models#6-entitymodel)>
* Parameters: None
* Permissions: CanSeeAllEntities

#### 2. GET: /api/Courses/{courseId}/Entities/All
* Description: Retrieves a list of all available entities for this course.
* Response Format: JSON of IEnumerable<[EntityModel](https://github.com/jGrader/APIs/wiki/Models#6-entitymodel)>
* Parameters: {courseId} of type int
* Permissions: CanSeeEntities

#### 3. GET: /api/Courses/{courseId}/Entities/Get/{entityId}
* Description: Retrieves the details of a particular entity.
* Response Format: JSON of [EntityModel](https://github.com/jGrader/APIs/wiki/Models#6-entitymodel)
* Parameters: {courseId} of type int and {entityId} of type int
* Permissions: CanSeeEntities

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

#### 4. PUT: /api/Courses/{courseId}/Entities/Update/{entityId}
* Description: Update an existing entity.
* Response Format: JSON of the updated [EntityModel](https://github.com/jGrader/APIs/wiki/Models#6-entitymodel)
* Parameters: {courseId} of type int and {entityId} of type int and {entity} of type [EntityModel](https://github.com/jGrader/APIs/wiki/Models#6-entitymodel) (JSON in the body of the message)
* Permissions: CanUpdateEntities

#### 5. DELETE: /api/Courses/{courseId}/Entities/Delete/{entityId}
* Description: Delete an existing entity.
* Response Format: HttpStatusCode
* Parameters: {courseId} of type int and {entityId} of type int
* Permissions: CanDeleteEntities