The following calls are currently available for the **Entities controller**:

#### 1. GET: /api/Courses/{courseId}/Entities/All
* Description: Retrieves a list of all available entities (rather useless).
* Response Format: JSON of IEnumerable<[EntityModel](https://github.com/jGrader/APIs/wiki/Models#6-entitymodel)>
* Parameters: None
* Permissions: None

#### 2. GET: /api/Courses/{courseId}/Entities/Get/{entityId}
* Description: Retrieves the details of a particular entity.
* Response Format: JSON of [EntityModel](https://github.com/jGrader/APIs/wiki/Models#6-entitymodel)
* Parameters: {entityId} of type int
* Permissions: None

#### 3. GET: /api/Courses/{courseId}/Entities/GetTask/{entityId} 
* Description: Retrieves the details of the Task to which a particular entity belongs to.
* Response Format: JSON of [TaskModel](https://github.com/jGrader/APIs/wiki/Models#5-taskmodel)
* Parameters: {entityId} of type int
* Permissions: None

#### 4. POST: /api/Courses/{courseId}/Entities/Add 
* Description: Add a new entity.
* Response Format: JSON of the added [EntityModel](https://github.com/jGrader/APIs/wiki/Models#6-entitymodel)
* Parameters: {entity} of type [EntityModel](https://github.com/jGrader/APIs/wiki/Models#6-entitymodel) (JSON in the body of the message)
* Permissions: CanCreateEntities

#### 4. PUT: /api/Courses/{courseId}/Entities/Update/{entityId}
* Description: Update an existing entity.
* Response Format: JSON of the updated [EntityModel](https://github.com/jGrader/APIs/wiki/Models#6-entitymodel)
* Parameters: {entityId} of type int and {entity} of type [EntityModel](https://github.com/jGrader/APIs/wiki/Models#6-entitymodel) (JSON in the body of the message)
* Permissions: CanUpdateEntities

#### 5. DELETE: /api/Courses/{courseId}/Entities/Delete/{entityId}
* Description: Delete an existing entity.
* Response Format: HttpStatusCode
* Parameters: {entityId} of type int
* Permissions: CanDeleteEntities