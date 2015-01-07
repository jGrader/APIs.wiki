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