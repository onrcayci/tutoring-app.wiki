# Test Tracking
This page shows the results of tests run for Deliverable 2. Tests are for the business methods, these include RESTful service tests and unit tests.

## RESTful Service Testing
As can be found in our [Quality Assurance Plan](https://github.com/McGill-ECSE321-Fall2019/project-group-7/wiki/Quality-Assurance-Plan), we use the the Advanced Rest Client to test our RESTful service, by sending requests from our controller class. **As we do not have access to the tutor and manager aspects of the application, RESTful service tests that require tutor return an error. There is no request to create a new course as we have no managers in our persistence**.

### Student

1. Create student: The screenshot shows that the student object was created, with the email, name and password provided
![Create Student](https://github.com/McGill-ECSE321-Fall2019/project-group-7/blob/master/Images/createStudent.png)

### Courses

2. Get course by name: The screenshot shows that an empty object was returned, because no course objects exist.
![](https://github.com/McGill-ECSE321-Fall2019/project-group-7/blob/master/Images/getCourseByName.png)
3. Get course by code
![](https://github.com/McGill-ECSE321-Fall2019/project-group-7/blob/master/Images/getCourseByCode.png)
4. Get course by institution: The screenshot shows that an empty object was returned, because no course objects exist.
![](https://github.com/McGill-ECSE321-Fall2019/project-group-7/blob/master/Images/getCourseByInstitution.png)

### Tutors

5. Get all tutors for a course
![](https://github.com/McGill-ECSE321-Fall2019/project-group-7/blob/master/Images/getTutorsByCourse.png)
6. Get tutor profile: Since no tutor exists, an error is returned explaining this.
![](https://github.com/McGill-ECSE321-Fall2019/project-group-7/blob/master/Images/getTutorProfile.png)
7. Get tutor schedule : Since no tutor exists, an error is returned explaining this.
![](https://github.com/McGill-ECSE321-Fall2019/project-group-7/blob/master/Images/getTutorScheduleByTutorName.png)

### Bookings
8. Create booking
![](https://github.com/McGill-ECSE321-Fall2019/project-group-7/blob/master/Images/createBooking.png)
9. View booking by student email
![](https://github.com/McGill-ECSE321-Fall2019/project-group-7/blob/master/Images/viewBookingByStudentEmail.png)
9. Modify booking : Since no tutor exists, the tutor object cannot be gotten in order to get the booking, so an error explaining this is returned
![](https://github.com/McGill-ECSE321-Fall2019/project-group-7/blob/master/Images/modifyBooking.png)
10. Cancel booking: 
![](https://github.com/McGill-ECSE321-Fall2019/project-group-7/blob/master/Images/cancelBooking.png)

### Ratings and reviews
11. Rate student: Given the student registered with the email mairead.maloney@sympatico.ca was saved and the rating was set initially as 0 so when the rating 12 is submitted the rating for the student is changed to 6.
![](https://github.com/McGill-ECSE321-Fall2019/project-group-7/blob/master/Images/rateStudent.png)

12. Rate tutor: As we have no tutor, we get the error no tutor created.
![](https://github.com/McGill-ECSE321-Fall2019/project-group-7/blob/master/Images/rateTutor.png)

13. Write review: It is unclear why this error is returned. We will be seeing a TA momentarily.
![](https://github.com/McGill-ECSE321-Fall2019/project-group-7/blob/master/Images/Screen%20Shot%202019-10-31%20at%209.23.10%20PM.png)

## Unit Test Coverage
As can be found in our [Quality Assurance Plan](https://github.com/McGill-ECSE321-Fall2019/project-group-7/wiki/Quality-Assurance-Plan), we used EclEmma to determine whether or not the full branch of code is covered by each test. The screenshot below shows the test coverage percentage for each business method implemented in the backend as well as the test coverage percentage of the whole back-end test suite (71.3%). The first column after the element (test) displays the number of instructions covered, the second column displays the number of instructions missed and the third column displays the number of total instructions.


![](https://github.com/McGill-ECSE321-Fall2019/project-group-7/blob/master/Images/Backend%20Test%20Coverage.jpeg)


