_Welcome to the e18-co225-Student-Results-Management-System wiki!_

# CO225 -Student Results Management System

Currently, there is no effective system to manage undergraduate students’ marks either it is handled manually or in spreadsheets. Therefore the aim of our project is to build a mobile application to automate the student grades management system process. Compared to the manual system this will save lots of time and also makes your work easier

This app will help the undergrads to **analyze their results and keep track** of them without the involvement of supervisors or lecturers.

### This system involves two user criteria:

* Student Batch Administrator has two roles who is also the batch representative as well as a student
* Students

### Objectives of our application

* Through our mobile application the batch representative for each field can register the courses. 
* The system will calculate their current GPA as well as the grades to be achieved to get the expected GPA of the user for upcoming semesters.
* our system will also be able to pre calculate the required exam marks for the expected grade of a particular course based on the continuous assessment (quizzes, assignments, projects ) marks for that course

* Admin extends the Student class with additional methods of add, edit and remove courses
* We have used firebase for authentication and to store and retrieve data.

<p align="center">

**Given below is the flow diagram of the project**
<kbd><img src="https://user-images.githubusercontent.com/73964224/155559955-fe803e98-714e-4734-921a-6cc406554196.jpg"></kbd>
</p>

### How the project was done...
* Initially modals such as Student, Admin, Course, Department were identified
* User Interface was designed roughly
* Basic functions were written for separate modals with comments
* Integrating the project with firebase firestore
* Authentication was done
    * We have used google signIn as the authentication method 
    * Only the mail address which ends with @eng.pdn.ac.lk can only signIn and access and the registration number can be identified using it
    * We get additional details such as full name and department for further usage
* Data structure was created in firebase
* Everything was combined with debugging



### Application Interface

### User Guide 
Given below is the user manual of the application in which the users can easily identify to operate the app.