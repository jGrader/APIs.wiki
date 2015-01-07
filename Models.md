#### 1. CourseModel
* Id : int
* Name : string
* CourseNumber : int
* ShortName : string
* Semester : int
* Year : int
* StartDate : DateTime
* EndDate : DateTime
* OwnerId : int

#### 2. CourseUserModel
* Id : int
* CourseId : int
* UserId : int
* ExtensionLimit : int
* ExcuseLimit : int

#### 3. UserModel
* Id : int
* Name : string
* Surname : string
* Email : string
* Username : string
* PasswordHash : string
* GraduationYear : string

#### 4. GradeComponentModel
* Id : int
* Name : string
* Percentage : int
* CourseId : int

#### 5. TaskModel
* Id : int
* Name : string
* CourseId : int
* GradeComponentId : int

#### 6. EntityModel
* Id : int
* Name : string
* Points : int
* BonusPoints : int
* OpenTime : DateTime
* CloseTime : DateTime
* TaskId : int

#### 7. SubmissionModel
* Id : int
* FileName : string
* FilePath : string
* TimeStamp : DateTime
* UserId : int
* EntityId : int

#### 8. FileModel
* Filename : string
* Contents : string
* Username : string