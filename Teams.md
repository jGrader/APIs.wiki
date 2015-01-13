The following URL structure exists for this controller:
>api/Courses/{courseId}/Teams/{action}/{teamId : optional}

The following calls are currently available for the **Teams controller**:

#### 1. GET: /api/Teams/All
* Description: Retrieves a list of all available Teams.
* Response Format: JSON of IEnumerable<[TeamModel](https://github.com/jTeamr/APIs/wiki/Models#11-teammodel)>
* Permissions: CanSeeAllTeams

#### 2. GET: /api/Courses/{courseId : int}/Teams/All
* Description: Retrieves a list of all available Teams for this course.
* Response Format: JSON of IEnumerable<[TeamModel](https://github.com/jTeamr/APIs/wiki/Models#11-teammodel)>
* Permissions: CanSeeTeams

#### 3. GET: /api/Courses/{courseId : int}/Teams/Get/{teamId : int}
* Description: Retrieves the details of a particular Team.
* Response Format: JSON of [TeamModel](https://github.com/jTeamr/APIs/wiki/Models#11-teammodel)
* Permissions: CanSeeTeams

#### 4. POST: /api/Courses/{courseId}/Teams/Add 
* Description: Add a new Team.
* Response Format: JSON of the added [TeamModel](https://github.com/jTeamr/APIs/wiki/Models#11-teammodel)
* Parameters: {Team} of type [TeamModel](https://github.com/jTeamr/APIs/wiki/Models#11-teammodel) (JSON in the body of the message)
* Permissions: CanCreateTeams

#### 5. PUT: /api/Courses/{courseId : int}/Teams/Update/{teamId : int}
* Description: Update an existing Team.
* Response Format: JSON of the updated [TeamModel](https://github.com/jTeamr/APIs/wiki/Models#11-teammodel)
* Parameters: {Team} of type [TeamModel](https://github.com/jTeamr/APIs/wiki/Models#11-teammodel) (JSON in the body of the message)
* Permissions: CanUpdateTeams

#### 6. DELETE: /api/Courses/{courseId : int}/Teams/Delete/{teamId : int}
* Description: Delete an existing Team.
* Response Format: HttpStatusCode
* Permissions: CanDeleteTeams