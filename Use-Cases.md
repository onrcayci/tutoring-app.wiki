# Use Case Diagrams

### Use Case Diagram 1 - Before the Booking : 

Before the student has made the booking, these are the use cases.

![Use Case Diagram 1 - Before the Booking : Before the student has made the booking, these are the use cases.](https://github.com/McGill-ECSE321-Fall2019/project-group-7/blob/master/Images/Before%20Booking.jpg)

### Use Case Diagram 2 - Booking Confirmation : 

Use cases that occur once student requested booking.

![Use Case Diagram 2 - Booking Confirmation : Use cases that occur once student requested booking.](https://github.com/McGill-ECSE321-Fall2019/project-group-7/blob/master/Images/Booking%20Confirmation.jpg)


### Use Case Diagram 3 - After the Booking : 

Once the booking has been made and confirmed, these are the use cases.

![Use Case Diagram 3 - After the Booking : Once the booking has been made and confirmed, these are the use cases.](https://github.com/McGill-ECSE321-Fall2019/project-group-7/blob/master/Images/After%20Booking.jpg)

# Use Case Descriptions and Flows

## Book Session
**Identifier:** U1

**Author:** Onur Çayci 

**Actor:** Student 

**Intention:** The intention of the student is to make a tutoring session booking. 

**Precondition:** They must not already have booking at desired booking time. 

**Main Scenario:** 

* Student logs in to the system.
* The system loads the main page. 
* Student searches by subject, course number or school
* When the subject or course number or school is found, student selects it. 
* System loads list of tutors for selection.
* Student selects tutor and views profile
* Student returns to list if they are not satisfied with the profile.
* If student likes the tutor profile, they select 'view availability'
* The system loads a calendar with tutor availabilities.
* Student selects a time slot.
* Student selects 'Book Session'
* System sends notification to tutor, allowing them to accept or rejects booking request.
* System randomly assigns room for the session.
* Student is alerted that their session was booked but is awaiting confirmation from tutor.
* Student closes the booking page and logs out. Student awaits confirmation.
* Student receives booking confirmation.

**Alternatives/Exceptions:**

* Student might enter incorrect username/ password, this might trigger system to password recovery. 
* If they don't find a subject, they can send a request to have it added.
* If there are no rooms available at the time of the booking, the booking request is denied
* The system crashes or does not respond before the save process. 
* Student stays logged in and creates, modifies or cancels other bookings.

**Postcondition:**

* Success: Booking is made, room is assigned, notifications are sent to tutor for confirmation.
* Failure: Booking is not created, or is rejected by tutor.

## Request Group Session Booking
**Identifier:** U2 

**Author:** Mairead Maloney 

**Actor:** Student 

**Intention:** The intention of the student is to request a group session. 

**Precondition:** The student must not already have session or group session at desired time, the student must have group session participants. 

**Main Scenario:** 

* Student logs in to the system.
* The system loads the main page. 
* Student searches by subject, course number or school
* When the subject or course number or school is found, student selects it. 
* System loads list of tutors for selection.
* Student selects tutor and views profile
* Student returns to list if they are not satisfied with the profile.
* If student likes the tutor profile, they select 'view availability'
* The system loads a calendar with tutor availabilities.
* Student selects a time slot.
* Student selects 'Request Group Session'
* Student fills out number of participants for the session.
* System confirms request was sent.
* System notifies manager of group session request.
* Student logs out and awaits group session confirmation.
* Manager responds to notification by manually assigning a room and then confirming session.
* Student receives confirmation notification.

**Alternatives/Exceptions:**

* Student might enter incorrect username/ password, this might trigger system to password recovery. 
* If they don't find a subject, they can send a request to have it added.
* The system crashes or does not respond before the save process. 
* Student stays logged in and creates, modifies or cancels other bookings.
* Manager rejects session, rejection notification is sent to student.

**Postcondition:**

* Success: Booking is made and saved.
* Failure: Booking is not made, or booking is rejected by manager. 

## Modify Booking
**Identifier:** U3 

**Author:** Melis Malki 

**Actor:** Student 

**Intention:** The intention of the student is to modify a booking. 

**Precondition:** The booking must already exist. 

**Main Scenario:** 

* Student logs in to the system.
* The system loads the main page. 
* Student selects the tab called ‘Bookings’. 
* The system fetches and loads the details of information of the bookings from the database. 
* Student selects the booking which s/he would like to modify. 
* The system displays the booking modifying view. 
* Student modifies the booking. 
* Student saves the changes. 
* The operator updates the file in the system. 
* Student closes the booking page and logs out. 

**Alternatives/Exceptions:**

* Student might enter incorrect username/ password, this might trigger system to password recovery. 
* 5.1 Student cannot find the necessary booking since it does not exist. In that case, student creates a new booking. 
* 8.1 The system crashes or does not respond before the save process. 
* 10.1 Student stays log in and creates a new booking or modifies another exist booking. 

**Postcondition:**

* Success: Booking is modified and saved.
* Failure: Booking is not changed, remains same. 

## Cancel Booking
**Identifier:** U4 

**Author:** Sani Haseeb 

**Actor:** Student 

**Intention:** The intention of the student is to cancel a booking. 

**Precondition:** The booking must already exist. 

**Main Scenario:** 

* Student logs in to the system.
* The system loads the main page. 
* Student selects the tab called ‘Bookings’. 
* The system fetches and loads the details of information of the bookings from the database (list of bookings). 
* Student selects the booking which s/he would like to cancel. 
* The system displays the booking. 
* Student selects cancel button at the bottom of the booking display page. 
* System asks Student to confirm cancellation. 
* The operator deletes the file in the system. 
* System returns to list of bookings
* Student closes the booking page and logs out. 

**Alternatives/Exceptions:**

* Student might enter incorrect username/password, this might trigger system to password recovery. 
* Student cannot find the necessary booking since it does not exist. 
* The system crashes or does not respond before the save process. 
* Student stays logged in and creates a new booking or modifies another exist booking. 

**Postcondition:**

* Success: Booking is modified and saved.
* Failure: Booking is not changed, remains same. 

## Rate Tutor, Optionally Write Review
**Identifier:** U5

**Author:** Murat Polat

**Actor:** Student 

**Intention:** The intention of the student is to write a review for a tutor. 

**Precondition:** The student must have completed a session with the tutor. 

**Main Scenario:** 

* Student receives notification at the end time of their booked and confirmed session. 
* Student logs in to the system.
* System loads main page
* System loads pop-up, with rating and review fields. 
* Student selects a number of stars out of 5 to rate the tutor.
* Student optionally fills out review box, with comments about the tutor's performance.
* Student selects 'Send' to send the review to the system.
* Tutor's profile is updated with new rating and review data.
* System loads main page.
* Students selects 'Log Out' and logs out.

**Alternatives/Exceptions:**

* Student might enter incorrect username/ password, this might trigger system to password recovery. 
* Student can press 'Skip' to skip submitting a rating/review. System loads main page. 
* Student stays logged in and creates, modifies or cancels other bookings.
* The system crashes or does not respond before the student selects 'Send'.
* The system fails when attempting to save rating/review information.
* The system fails when trying to update tutor's page.

**Postcondition:**

* Success: Rating/review is saved and posted to tutor's profile page.
* Failure: Rating/review is not saved or posted. 
