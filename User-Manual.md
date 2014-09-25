Welcome to OpenSubmit !

OpenSubmit is a small web application for managing student assignment solutions in a university environment. It separates between the **student frontend**, the **teacher backend** and the **test machines**. Frontend and backend are web pages implemented in one web application, while the software running on the test machines is a separate piece of code.

The **student frontend** offers the most simple interface possible for submitting assignment solutions and checking their status. The interface is expected to be self-explanatory, so that students need no separate introduction. It allows to:

* ... choose courses to participate in.
* ... see the list of open assignments for these courses.
* ... submit solutions for these assignments, either as single person or as group of students.
* ... see the grading / code validation status for these solutions.
* ... see the characteristics of code evaluation machines.

The root page of the web application is the login screen for the student frontend. 

[[images/front_start.png]]
[[images/front_dashboard.png]]

The **teacher backend** allows to manage courses, assignments, users and gradings. Students are informed about the progress of their correction and their final grade via eMail and the frontend page. The teacher backend pages can be reached with the link in the lower left corner of the student frontend.

[[images/backend_start.png]]
[[images/backend_submissions.png]]

The unique capability of OpenSubmit is the support for coding assignments, were students upload their programming exercise solution as source code archive. When correctly installed (see [[installation instructions|Installation Instructions]]), this feature is easily available for people creating and managing assignments. Any attachment to an assignment solution is unpacked and tested for compilation on separate machines. Non-compiling assignment solutions are rejected by the system before the deadline. This makes the life of the corrector less miserable, because after the deadline, all gradable solutions are 'valid' (e.g. compile). Students also seem to like the idea of having a validated solution, so that they do not fail due to technical difficulties at the correctors side.

Since OpenSubmit is only for assignment submission, it has no management of course participants. Everybody who can perform a successful login can submit solutions. We expect you to have an institute-specific OpenID provider, otherwise you need to contribute your own patches for authentication.

The following pages describe some typical tasks when using the OpenSubmit system:

* [[Installation Instructions]] for setting up a OpenSubmit installation, including the test machines.
* [[User Management]] for the administrator in the teacher backend.
* [[Course Management]] for course owners.
* [[Grading Procedure]] for submissions in the teacher backend.

