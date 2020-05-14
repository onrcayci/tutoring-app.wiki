![Architecture Model](https://github.com/McGill-ECSE321-Fall2019/project-group-7/blob/master/Images/Architecture%20Model%20v3.jpg)

# Table of Contents  
* [Frontend](#Frontend)  
* [Backend](#Backend)
  * [Services](#Services)
* [Persistence](#Persistence)

# Frontend 
Frontend is divided into two components: Web Frontend and Android Fronted. Both components are similar. The student has access to the same pages with the same properties in both components. 


The student is directed to Home Page after logging in or signing up to the application. All pages contains a navigation bar with  "Search", "Profile", and "Logout" selections. Selecting 'Search' leads to Home Page. 'Profile' choice leads to Student Profile Page  and 'Logout' choice leads to pop up with "Are you sure?" message. Selecting "Yes" leads to the Login page and "No" leads back to the current page. 

## Home Page
Home page is the first page loaded when the student logs in or signs up to the application. This page includes one search bar which lets the student search tutors by specifying the course name, the course code or the institution name. There are three options under the search bar: "Search By Course Name", "Search By Course Code" and "Search By Institution." These options let us search necessary tutors faster by narrowing the data with classification. If any result is found for the search, Tutor List Page shows up. Otherwise, the message "Course currently not offered!" shows up and it leads to Request Course Form which students can use for requesting a new course from the admin.

## Request Course Form
The student enters queries in text boxes for Course Name, Course Code, Institution Name, Faculty Name, and Education Level. By clicking "Submit", the request is sent to Admin. The student can cancel the request by using "Cancel" before submitting the request. 

## Tutor List Page
This page gives the list of applicable tutors for the search. For each tutor, a photo, name, wage, and rate are showed up in the list.The student views a tutor's profile by clicking the name of the tutor in the list. 

## Tutor Profile Page
Each tutor has a page to display the information of that profile to the student which includes a photo, name, rate, wage, reviews, schedule and course list that tutor is eligible for. The student can book a session with the tutor by clicking "Book" . 

## Booking Form
There are two versions of Booking Form: one for creating a booking session and the other one for modifying. For both versions, the student enters queries in text boxes for Student Email, Tutor Name, Course Name, Date, Start Time and Duration. The only difference is text boxes are filled with previous information in modifying and they are empty in creating a booking. In this way, the information that the student does not want to change is going to stay the same. Note about group session displays at the end of the form. The note states that "For Group Session please contact the Admin via email or phone.".In addition, when the student selects "Submit" the booking session, the booking is sent to tutor for confirmation and leads the student to Home Page. 

## Student Profile Page
Each student has a page to display the information of that profile which includes a photo, name, rate, reviews, current bookings and old bookings. 

Under the current bookings section, sessions booked by the student but not attended yet are listed. For each booking, the page displays the information of tutor name, course name, assigned room, date and time. There will be "Modify" and "Cancel" options next to each booking. The student is directed to Booking From by clicking "Modify" to change details. If the student wants to cancel the session, pop up comes up and asks the student if s/he is sure. In the end, it leads back to Student Profile Page. 

Under the old bookings section, past booking sessions which the student attended are listed. For each booking, the page displays the same information with the ones in the current booking section. There will be a "Rate" option instead of 'Modify' or 'Cancel'. By selecting Rate, the page leads the student to Review Booking Form. 

## Review Booking Form
The student enters queries in text boxes for Rate and Review. The rate is out of five and only integer numbers can be given. Review part is optional, where the student can write his/her comments regarding the specified booking session. By selecting 'Submit', the rate of the tutor is recalculated with new value and both the new rate and the review is displayed on the tutor's profile page. 

# Backend
The backend provides services to the frontend through RESTful Services. RESTful API methods depend on the Services component, which communicates with the Persistence component. 

## Services

### Student Management 
The student can create a profile for him/herself by clicking 'Signup'. Clicking 'Submit' creates a student profile in the database by a RESTful POST request.

### Tutor Management
The student can manage students by viewing a list of all of the tutors for the specified course with the help of a RESTful GET request. From there, the student selects a tutor by clicking its name. It is brought to the tutor's profile, where s/he can view the information like wage, rate, schedule, and course list. This is also done with the help of the two RESTful GET requests. Both use the tutor's name to retrieve the information from the database: one for the schedule and one for another information.

### Course Filtration
The student can filter courses from the course database by using the search bar and clicking 'Search By Code',  'Search By Name' , or 'Search By Institution' in Home Page. It is done with the help of RESTful GET requests. 

### Booking Management
The student can create, modify and cancel the booking sessions. Clicking 'Book' in Tutor Page will direct the student to a Booking Form where can be filled with the requested information to create a booking session. Clicking 'Submit' creates a booking in the database by a RESTful POST request. Clicking Modify in Student Page for the specified booking session will direct the student to a Booking Form again bu this time the page is filled with data by a RESTful GET request that retrieves booking information. The student can update the corresponding fields seen in the database for that booking by using PUT requests. The student can also cancel the booking session by clicking 'Cancel' in Student Page for a specified booking session. It directs the student to pop up which states 'Are you sure?'. By clicking yes, the booking session will be erased from the database with the help of a RESTful DELETE request. 

### Review Management
Clicking 'Rate' in Student Profile Page will direct the student to a Review Form where can be filled with the requested information to create a review for the specified booking session. Clicking 'Submit' creates a review in the database by a RESTful POST request. 

# Persistence
This component communicates directly with the database to persist objects. It allows the Services component to provide services mentioned above. 