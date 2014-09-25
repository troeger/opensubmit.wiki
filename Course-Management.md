Course management involves the management of assignments, submissions and their gradings. Introducing a new course in the OpenSubmit system involves the steps described below.

## Course creation 

In the teacher backend, new courses can be created by users having the _Superuser status_ flag activated in their user settings. By default, this is only the case for the superuser you created during the [[installation|Installation Instructions]].

In the _Courses_ section of the backend landing page, you can create a new course. The most important settings are the course owner and the student tutors (see also the [[description of user roles|User Management]]). 

If you want to allow group work in your course assignments, set the _Max authors_ setting to a value greater than 1.

The _Active_ checkbox decides if any assignments from this course are shown to the students, regardless of their deadlines. This allows to put courses in an 'archive' mode after the term is over.

[[images/backend_coursedetails.png]]

## Grading scheme creation

Before you can create assignments for students, you must think about the grading scheme. A grading scheme is an arbitrary collection of gradings, were each grading either means 'pass' or 'fail'. For this reason, you first need to create some gradings (w.g. 'A', 'B', 'C', 'D', 'E', 'F') before you put them together as one named grading scheme.

[[images/backend_gradingschemes.png]]

## Assignment creation

With an existing course and grading scheme, you can now create a new assignment. Assignments have a set of mandatory properties:

* The title of the assignment.
* The course this assignment belongs to.
* The download URL for the task description. Tis is typically some PDF file on the course home page.
* The grading scheme being applied to this assignment.

You also configure three relevant dates:

* The _publish at_ date is the time when the assignment will become visible for the students. 
* The _soft deadline_ is the one being shown to the students in the frontend. The countdown for the remaining time also relies on this value.
* The _hard deadline_ is the one after which to more submissions for this assignment are possible. After this deadline, the assignment also disappears from the list of open assignments in the frontend. 

In the time period between soft and hard deadline, the countdown for the assignment in the frontend remains at zero. The distinguishing is intended for the typical late-comers, which try to submit their solution shortly after the deadline. Broken internet, time zone difficulties, dogs eating the homework ... we all know the excuses.

If you don't like the idea, simply set soft and hard deadline to the same timestamp.

### Attachments

TBD

[[images/backend_assignmentdetails.png]]

When all assignments and course settings are in place, the [[grading procedure|Grading Procedure]] can take place after the hard deadline.

