The Database currently consists of the following entities and related fields:

Student 
* Student_Number PK
* Student_FName
* Student_LName
* Student_Email
* Student_Password

Instructor 
* Instuctor_Username PK
* Instuctor_FName
* Instuctor_LName
* Instuctor_Email
* Instuctor_Password

Faculty 
* Faculty_ID PK
* Faculty_Name

Course 
* Course_Code PK
* Course_Name
* Course_Description
* Course_Image
* Course_Rating
* Course_Visibility 
* Course_Instructor FK
* Course_Faculty FK

Enrolment 
* Enrolment_ID PK
* Enrolment_Student FK
* Enrolment_Instructor FK

Review
* Review_ID PK
* Review_Student FK
* Review_Course FK
* Review_Rating
* Review_Description
