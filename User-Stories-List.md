# Winter 2021 - Fall 2021 DP Team's List:

## Student User Stories: 

### Shorter-term user stories:

* [x] As a Student, I want to be able to build and edit a circuit so I can complete assignments. 

* [x] As a Student, I want to be able to run simulations on a circuit so that I can verify my circuit designs. 

* [x] As a student, I want to be able to undo a change I made to a given/assigned circuit so I can correct mistakes I made.

* [x] As a student, I want to be able to clear the circuit I made so that I can start from scratch and save time. 

* [ ] As a student, I want to be able to login using my McGill credentials so that I have a dedicated workspace to keep track of work. 

Acceptance Criteria: 

* User logs in by inputting their McGill credentials 

* If email is “mail.mcgill.ca”, then student UI is shown to user once login is successful 

* If email is “mcgill.ca”, then professor UI is shown to user once login is successful 

* If email is not in McGill database, an error is displayed informing user of this 

* If password does not match records, an error informs user of this and is displayed 

***

* [ ] As a student, I want to be able to save my work on an assignment so that I can finish my work at my own pace. 
 
Acceptance Criteria: 

* Save button is on the screen 

* Once save button clicked, user’s circuit is sent to backend and stored in database, and is associated to the assignment the user was doing at the time of saving the circuit 
***

* [ ] As a student, I want to be able to make subcircuits so that I can reuse them in larger circuits and save time.  

Acceptance Criteria: 

* Subcircuit is created by selecting components placed on a grid and right clicking, then selecting option “Create subcircuit” from dropdown menu. 

* Subcircuit cannot contain independent power sources and cannot contain “open” nodes, unconnected to anything, unless it is an open node belonging to a component of type “port”: if this is the case, screen will display error message informing user of the violation 

* Subcircuit, once created, will appear on the right hand menu of devices to choose from 

* SVG of the subcircuit will dynamically be created to display as many nodes as there are ports in the subcircuit, and sizing of the subcircuit will be adjusted to that (option: have a preset number of options for ports) 

* For reuse, student clicks on subcircuit SVG on right hand menu and places it on grid 

* Any component can be connected to the nodes of a subcircuit corresponding to its ports 

* Simulations can be run on a circuit containing a subcircuit component  
***

* [ ] As a student, I want to be able to view all the courses I am taking so that I can keep track of where my assignments belong. 

* [ ] As a student, I want to be able to view the history of all assignments so that I can keep track of my work in a course.  

* [x] As a student, I want to be able to see timing diagrams so that I can understand circuit behavior over time. 

* [ ] As a Student, I want to be able to perform simulations on a black-box element so that I can identify the circuit element under test.

### Longer-term nice-to-haves:

* [ ] As a student, I want to be able to export the circuit(s) I made and result(s) I got to a PDF file so that I can submit my assignment to MyCourses 

* [ ] As a student, I want to be able to view one assignment question at a time while I build the circuit for it side-by-side so that I have all information needed in one place.  

* [ ] As a Student, I want to be able to ask questions to the Teaching assistant so that I can understand the operation of circuit models under simulation.  


## Professor User Stories: 

### Shorter-term user stories:

* [ ] As a professor, I want to be able to create separate courses in my account to keep track of all the courses I am teaching.  

Acceptance Criteria: 

* Button to add a course to account is displayed on page of list of courses 

* Once clicked, professor prompted for course name and term and year 

* Once professor confirms info by clicking on “Create Button”, course stored in backend and confirmation of success is displayed to professor 

* If creating a course with duplicated information (same name and term+year), error message is displayed informing user of duplication and disallowing creation of course 

***

* [ ] As a professor, I want to be able to delete courses in my account to declutter my account. 

Acceptance Criteria: 

* Delete button is displayed on page of list of courses 

* Professor must select course before clicking delete 

* If no course is selected, error is shown informing them to select a course 

* If course does not exist, error is returned  

* If successful, course is removed from database and list of courses and so are any entities relying on it 

***

* [ ] As a professor, I want to be able to create an assignment so that all students of a certain course can access the assignment. 

* [ ] As a professor, I want to be able to login using my McGill credentials so that I have a dedicated workspace to keep track of all my courses.  

Acceptance Criteria: 

* User logs in by inputting their McGill credentials 

* If email is “mail.mcgill.ca”, then student UI is shown to user once login is successful 

* If email is “mcgill.ca”, then professor UI is shown to user once login is successful 

* If email is not in McGill database, an error is displayed informing user of this 

* If password does not match records, an error informs user of this and is displayed 

***

* [ ] As a professor, I want to be able to give a TA edit permissions to a course I am teaching. 

Acceptance Criteria: 

* Professor must select a course from list of courses to expand its info in a new page 

* Edit button is displayed on new page along with course information: name, term, students, assignments, TA’s 

* Once clicked, professor can edit course information: name, term, students in course, assignments, TA’s 

* A search bar is displayed where professor can type a McGill student’s name and a list of course TA’s is displayed below search bar 

* If student is found, dropdown menu appears with student name professor can select, and add as TA where the student’s name will now appear in the TA list  

* If student is not found, no results in dropdown are shown and TA list is not modified 

***

* [ ] As a professor, I want to be able to revoke a TA's edit permissions to a course I am teaching. 

Acceptance Criteria:  

* Professor must select a course from list of courses to expand its info in a new page 

* Edit button is displayed on new page along with course information: name, term, students, assignments, TA’s 

* Once clicked, professor can edit course information: name, term, students in course, assignments, TA’s 

* List of TA’s and a revoke button are displayed 

* Professor must select a TA to revoke their permission then click “Revoke”, and a confirmation request to delete said TA is displayed on screen 

* If professor confirms, student no longer has TA privileges for professor’s course and is no longer displayed in TA list 

* If professor denies, TA list is unchanged and student maintains TA privileges for course 

* If no TA is selected before clicking “Revoke”, error is displayed on screen 

***

* [ ] As a professor, I want to add another professor to the course so that he or she can also view, access, and modify the course. 

* [ ] As a professor, I want to be able to delete an assignment that I've created so that I can declutter the course page. 

* [ ] As a professor, I want to be able to use netlists to create black-box elements so that students can try to identify the circuit element. 

* [ ] As a professor, I want to be able to create black-box elements using the GUI so that students can try to identify the circuit element. 

### Longer-term nice-to-haves:

* [ ] As a professor, I want to be able to optionally upload a PDF attachment when creating an assignment. 

* [ ] As a professor, I want to be able to delete an assignment PDF that I can be flexible in how much information to give for an assignment. 

## Professor User Stories: 

### Shorter-term user stories:

* [ ] As a TA, I want to be able to give certain students access to a course when they are enrolled in it so that they have access to the assignments. 

* [ ] As a TA, I want to be able to create an assignment so that all students of a certain course can access the assignment. 

Acceptance Criteria: 

* Create assignment button appears on course homepage for professor 

* Once clicked, professor prompted for assignment name, deadline, and attachments of type PDF  

* Button to finalize creation is displayed on screen, when clicked, assignment is created in backend 

* If assignment missing a name or deadline, error is displayed 

* If assignment missing PDF attachment, no error is displayed (for flexibility for future implementation... perhaps this added feature will prove to be too complex) 

* If owning course is missing, error is displayed 

***

* [ ] As a TA, I want to be able to delete an assignment that I've created so that I can declutter the course page. 

### Longer-term nice-to-haves:

* [ ] As a TA, I want to be able to optionally upload a PDF attachment when creating an assignment. 

* [ ] As a TA, I want to be able to delete an assignment PDF that I can be flexible in how much information to give for an assignment. 

* [ ] As a TA, I want to be able to answer questions and provide feedback to students so that they gain clarity/understanding on the concepts being introduced/tested with a lab.  
