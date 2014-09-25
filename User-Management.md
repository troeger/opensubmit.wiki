The application relies on a combination of users roles and course-specific settings. Please consider carefully who you give which permissions, especially when students are involved. Before starting to create accounts, please understand the distinguishing between **student frontend** and **teacher backend**, as explained in the [[user manual|User Manual]].

### Enable users to work in the backend

* Make sure that the user has an account. It can be either manually created in the backend, or the user exists already as student within the system.
* Go the the _Users_ section of the teacher backend. Edit the details of the according user.
  * Make sure that _Staff status_ is activated. Otherwise, he/she has no chance to enter the teacher backend at all.
  * Assign the user either to the _Course Owners_ or the _Student Tutors_ group. Course owners can do nasty things, such as re-defining grading schemes and modifying assignments. You typically never want a student to have these rights, even though he might act as corrector for you. _Student tutors_ only have the generic right to edit submissions, especially for grading.

[[images/backend_userdetails.png]]

### Give rights for particular courses

Users being enabled to work in the backend cannot automatically have access to courses or submissions. They also must be explicitely assigned to a course:

* Create or edit the course details in the _Courses_ section of the teacher backend.
* Choose the course owner in the _Owner_ section.
* Choose some student tutors for this course in the _Tutors_ section.

[[images/backend_coursedetails.png]]

