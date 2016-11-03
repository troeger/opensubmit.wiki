Course management involves the management of assignments, submissions and their gradings. Introducing a new course in the OpenSubmit system involves the steps described below.

## Course creation 

In the teacher backend, new courses can be created by users having the _Superuser status_ flag activated in their user settings. By default, this is only the case for the superuser you created during the [[installation|Installation Instructions]].

In the _Courses_ section of the backend landing page, you can create a new course. The most important settings are the course owner and the student tutors (see also the [[description of user roles|User Management]]). 

If you want to allow group work in your course assignments, set the _Max authors_ setting to a value greater than 1.

The _Active_ checkbox decides if any assignments from this course are shown to the students, regardless of their deadlines. This allows to put courses in an 'archive' mode after the term is over.

The LTI key and LTI passphrase are optional. You need to configure them if you want other learning management systems (LMSs), such as Moodle, to integrate OpenSubmit into their content. In this case, the LMS needs a key and a passphrase that you configure separately for each OpenSubmit course. This makes sure that the system knows automatically the course in which the external LMS user is interested in. Such users don't need to perform any authentication, OpenSubmit believes in the identify information forwarded by the LMS. If the user already exists with the same email address, the LMS identity is added to his social login credentials.

## Linking to the course assignments

Depending on the authentication provider, students get automatically an account and end up on the student dashboard. By default, none of the existing active courses in OpenSubmit is linked to them. This leads to the fact that they can't see any course assignments by default.

If you want to make sure that students automatically see the assignments for your course, you need to tell OpenSubmit the  course ID when entering it. This can be done by linking to a course-specific OpenSubmit URL, for example on your group home page or in your LMS. The URL is shown in the course details page.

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

### Student File Uploads

Each assignment can be configured to expect a file upload as part of the student solution submission. For the ease of internal management, only one file per submission is allowed. Students typically submit archives (ZIP / TGZ) or PDF files, but the system puts no restrictions on this.

You can find the enabling checkbox for student uploads below the grading scheme setting. If you enable this, a unique feature of OpenSubmit become available - the validation of student submissions.

### Student File Validations

#### Compilation tests

The _Compile test ?_ flag declares if the student code should be compiled after it was submitted. If this is set, both the commands `./configure` (allowed to fail) and `make` (not allowed to fail) are called in the directory where the student code was unpacked on the test machine.

#### Validation tests

The _Validation Script_ is executed *automatically* for each student submission. Details about how to write such a thing are described on a [[separate page|Validators]]. Submissions failing in this test are visible marked as 'validity test failed' (see [[submission state model|Submission States]]) for the student. Furthermore, they get an e-mail about this problem. The validation script can be a single file or an archive.

The _Download of validation script ?_ flag defines if the students should get a link on their Dashboard to the validation script / archive. This makes programming for the students much more easy, since the can locally if their uploaded code would pass the validation checks.

The _Full test script_ is very similar to the validation script, the programming rules are [[the same|Validators]]. The main difference is that these test results are not visible to the students. There is no visible indication on the student side, there are also no emails. The tests are executed after the hard deadline, since they are assumed to be long-running and resource expensive. They are intended to support the teachers in their grading with additional information.  

The _Support files_ archive is a set of files that you want to have in the directory of the student submission, regardless of what is done. This works in addition to the semantics above. All in all, the following happens on the executor:

  * A temporary directory is created. Let's call it `tmp` for the moment.
  * The student submission is downloaded into `tmp`.
  * If the student submission is an archive, it is unpacked in `tmp`.
  * The support files archive is downloaded, if given, and also unpacked in `tmp`. 
  * On compilation: `./configure` and `make` are called and the results are reported.
  * On validation: 
    *  `./configure` and `make` are called.
    * The validator script is downloaded. If it is an archive, it is unpacked into `tmp`. 
    * The validator is executed and the results are reported.
  * On full test: 
    * `./configure` and `make` are called.
    * The full test script is downloaded. If it is an archive, it is unpacked into `tmp`. 
    * The full test is executed and the results are reported.

The _Test machines_ box allows you to choose which executors will take care of this assignment. Students can see the details of the chosen machines on their dashboard, e.g. the installed compiler version.

The _Timeout for tests_ value defines how long student code is allowed to run on the test machines. This should be some expected maximum value for correct solutions, and serves as last line of defense against broken or never-ending student code. Code extending this timeout value is marked as 'validity test failed' (see [[submission state model|Submission States]]).

When all assignments and course settings are in place, the [[grading procedure|Grading Procedure]] can take place after the hard deadline.