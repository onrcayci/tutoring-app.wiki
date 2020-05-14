# Root
This link will show the search bar ,which can be used to access to get all tutors for specific course, and routes that can be accessed to sign-in/up.

**Route**: http://ecse321project-backend-3217.herokuapp.com/

## createStudent

**Operation**: `POST`  

**Parameters**: 

|Parameter | Type | Description|   
|--------- | ---- | -----| 
name|String|Name of the new student
email|String|Email of the new student
password|String|Password of the new student

**Function**:Creates a new student in the database.

**URL**: http://ecse321project-backend-3217.herokuapp.com/student/create

**URL Example**: http://ecse321project-backend-3217.herokuapp.com/student/create?name=studentName&email=student@mail.mcgill.ca&password=password123

## getCourseByName

**Operation**: `GET`  

**Parameter**: 

|Parameter | Type | Description|   
|--------- | ---- | -----| 
name | String | Name of the course

**Function**: Returns all courses with the specified name.

**URL**: http://ecse321project-backend-3217.herokuapp.com/courses/courseName/{name} 

**URL Example**: http://ecse321project-backend-3217.herokuapp.com/courses/courseName/Calculus

## getCourseByCode

**Operation**: `GET`  

**Parameter**: 

|Parameter | Type | Description|   
|--------- | ---- | -----| 
code| String | Code of the course

**Function**: Returns all courses with the specified course code.

**URL**: http://ecse321project-backend-3217.herokuapp.com/courses/courseCode/{code} 
 
**URL Example**: http://ecse321project-backend-3217.herokuapp.com/courses/courseCode/ECSE321

## getCourseByInstitution

**Operation**: `GET`  

**Parameter**: 

|Parameter | Type | Description|   
|--------- | ---- | -----| 
institution| String | Institution of the course

**Function**: Returns all courses with the specified institution.

**URL**: http://ecse321project-backend-3217.herokuapp.com/courses/courseInst/{institution} 
 
**URL Example**: http://ecse321project-backend-3217.herokuapp.com/courses/courseInst/McGill

## getTutorsOfCourse

**Operation**: `GET`  

**Parameter**: 

|Parameter | Type | Description|   
|--------- | ---- | -----| 
course| String | Name of the course

**Function**: Returns all tutors for the specified course.

**URL**: http://ecse321project-backend-3217.herokuapp.com/{course}  

**URL Example**: http://ecse321project-backend-3217.herokuapp.com/Calculus

## getTutorProfile

**Operation**: `GET`  

**Parameter**: 

|Parameter | Type | Description|   
|--------- | ---- | -----| 
name| String | Name of the tutor

**Function**:Returns a tutor with the specified name.

**URL**: http://ecse321project-backend-3217.herokuapp.com/tutors/{name}  

**URL Example**: http://ecse321project-backend-3217.herokuapp.com/tutors/NameSurname

## getTutorScheduleOfTutor

**Operation**: `GET`  

**Parameter**: 

|Parameter | Type | Description|   
|--------- | ---- | -----| 
name| String | Name of the tutor

**Function**:Returns a tutor schedule for the specified tutor.

**URL**: http://ecse321project-backend-3217.herokuapp.com/tutors/{name}/schedule  

**URL Example**: http://ecse321project-backend-3217.herokuapp.com/tutors/NameSurname/schedule

## createBooking

**Operation**: `POST`  

**Parameters**: 

|Parameter | Type | Description|   
|--------- | ---- | -----| 
email|String| Email of the student
name|String|Name of the tutor
roomCode|String|Code of the room
courseName|String|Name of the course
duration|String|Duration of the booking session
date|Date|Date of the booking session
startTime|LocalTime|Start time of the booking session

**Function**:Creates a new booking in the database.

**URL**: http://ecse321project-backend-3217.herokuapp.com/booking/create

**URL Example**:http://ecse321project-backend-3217.herokuapp.com/booking/create?email=student@mail.mcgill.ca&name=tutorName&roomCode=R1&courseName=Calculus&duration=1&date=2019-11-22&startTime=13:30

## rateStudent

**Operation**: `PUT`  

**Parameters**: 

|Parameter | Type | Description|   
|--------- | ---- | -----| 
email|String| Email of the student
rate|int|New rate given by student to the tutor 

**Function**:Changes the rate of a student in the database.

**URL**: http://ecse321project-backend-3217.herokuapp.com/booking/rateStudent

**URL Example**: http://ecse321project-backend-3217.herokuapp.com/booking/rateStudent?email=student@mail.mcgill.ca&rate=3

## rateTutor

**Operation**: `PUT`  

**Parameters**: 

|Parameter | Type | Description|   
|--------- | ---- | -----| 
name|String|Name of the tutor
rate|int|New rate given by student to the tutor 

**Function**:Changes the rate of a tutor in the database.

**URL**: http://ecse321project-backend-3217.herokuapp.com/booking/rateTutor

**URL Example**: http://ecse321project-backend-3217.herokuapp.com/booking/rateTutor?name=tutorName&rate=4

## createReview

**Operation**: `POST`  

**Parameters**: 

|Parameter | Type | Description|   
|--------- | ---- | -----| 
email|String| Email of the student
name|String|Name of the tutor
date|Date|Date of the booking session
comment | String | Comment written as review
isAuthor| boolean| Criteria to determine if it is a student review or tutor review

**Function**:Creates a new review in the database.

**URL**: http://ecse321project-backend-3217.herokuapp.com/booking/review

**URL Example**: http://ecse321project-backend-3217.herokuapp.com/booking/review/?email=student@mail.mcgill.ca&name=tutorName&date=2019-11-22&comment=Perfect%20session&isAuthor=true

## viewBooking

**Operation**: `GET`  

**Parameter**: 

|Parameter | Type | Description|   
|--------- | ---- | -----| 
email| String | Email of the student

**Function**:Returns all bookings for the specified student. 

**URL**: http://ecse321project-backend-3217.herokuapp.com/student/{email}/bookings

**URL Example**: http://ecse321project-backend-3217.herokuapp.com/student/student@mail.mcgill.ca/bookings

## modifyBooking

**Operation**: `PUT`  

**Parameters**: 

|Parameter | Type | Description|   
|--------- | ---- | -----| 
email|String| Email of the student
oldName|String|Name of the oldtutor
newName|String|Name of the new tutor
roomCode|String|Code of the room
courseName|String|Name of the course
duration|String|Duration of the booking session
oldDate|Date|Old date of the booking session
newDate|Date|New date of the booking session
startTime|LocalTime|Start time of the booking session

**Function**:Changes the tutor, the course, the duration, the date or the time of a booking in the database.

**URL**: http://ecse321project-backend-3217.herokuapp.com/booking/modify

**URL Example**: http://ecse321project-backend-3217.herokuapp.com/booking/modify?email=student@mail.mcgill.ca&oldName=oldTutorName&newName=newTutorName&roomCode=R1&courseName=Calculus&duration=1&oldDate=2019-11-22&newDate=2019-11-21&startTime=13:30

## deleteBooking

**Operation**: `DELETE`  

**Parameters**: 

|Parameter | Type | Description|   
|--------- | ---- | -----| 
email|String| Email of the student
name|String|Name of the tutor
date|Date|Date of the booking session  

**Function**: Deletes a booking from the database.

**URL**: http://ecse321project-backend-3217.herokuapp.com/booking/cancel

**URL Example**:http://ecse321project-backend-3217.herokuapp.com/booking/cancel?email=student@mail.mcgill.ca&name=tutorName&date=2019-11-22