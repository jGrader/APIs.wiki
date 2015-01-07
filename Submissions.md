The following calls are currently available for the **Submissions controller**:

#### 1. GET: /api/Submissions/All
* Description: Retrieves a list of all available submissions (rather useless).
* Response Format: JSON of IEnumerable<[SubmissionModel](https://github.com/jGrader/APIs/wiki/Models#7-submissionmodel)>
* Parameters: None
* Permissions: None

#### 2. GET: /api/Submissions/Get/{submissionId}
* Description: Retrieves the details of a particular submission.
* Response Format: JSON of [SubmissionModel](https://github.com/jGrader/APIs/wiki/Models#7-submissionmodel)
* Parameters: {submissionId} of type int
* Permissions: None

#### 3. POST: /api/Submissions/Add 
* Description: Add a new submission.
* Response Format: JSON of the added [SubmissionModel](https://github.com/jGrader/APIs/wiki/Models#7-submissionmodel)
* Parameters: {submission} of type [SubmissionModel](https://github.com/jGrader/APIs/wiki/Models#7-submissionmodel) (JSON in the body of the message)
* Permissions: None

#### 4. POST: /api/Submissions/UploadFile/{courseId}/{entityId}
* Description: Upload a file on the server.
* Response Format: string containing the file location
* Parameters: {courseId} of type int, {entityId} of type int, {file} of type [FileModel](https://github.com/jGrader/APIs/wiki/Models#8-filemodel) (JSON in the body of the message)
* Permissions: None

#### 5. PUT: /api/Submissions/Update/{submissionId}
* Description: Update an existing submission.
* Response Format: JSON of the updated [SubmissionModel](https://github.com/jGrader/APIs/wiki/Models#7-submissionmodel)
* Parameters: {submissionId} of type int and {submission} of type [SubmissionModel](https://github.com/jGrader/APIs/wiki/Models#7-submissionmodel) (JSON in the body of the message)
* Permissions: None

#### 6. DELETE: /api/Submissions/Delete/{submissionId}
* Description: Delete an existing submission.
* Response Format: HttpStatusCode
* Parameters: {submissionId} of type int
* Permissions: None