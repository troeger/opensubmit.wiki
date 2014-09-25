The grading of student submissions follows the same workflow, regardless of the fact if you have code evaluation activated or not. 

## Short version

* Open each of the submissions in the teacher backend.
* Decide for a grading, based on the provided information.
* Add grading notes and a grading file for the student as feedback.
* Mark the submission as **grading finished** if you are done with it.
* Repeat with all submissions.
* Close and notify all finished submissions as bulk action on the overview page.

Repeat that for each of your assignments.

When the course ends, use the action 'Show grading table' in the course overview to see all assigments gradings for all students in one table.

## Long version

The *Submissions* section in the teacher backend shows you all submissions for the courses you belong to. On the right side of the overview page, different filtering options are available.

[[images/backend_submissions.png]]

The most important thing is the distinguishing between **non-graded**, **graded** and **closed** submissions. For more details, check also the [[submission state model|Submission States]].

**Non-graded** submissions are the ones that were submitted (and successfully validated) before the hard deadline. Your task is to go through these submissions and decided for a particular grading. If this is done, than the grading is marked as being completed for this particular submission. This moves it into the **graded** state.

When all gradings are done, then the submissions can be **closed**. This is the point in time were the status for the students changes, before that, no notification is done. The idea here is to first finish the grading - maybe with multiple people being involved - before notifying all students about their results. Only submissions in the **graded** status can be closed - this is a safeguard to not forget the finishing of some grading procedure.

### Editing submission details

The submission details dialogue shows different information:

[[images/backend_submissiondetails.png]]

Students can choose a set auf *authors* for the solutions. The maximum number is limited by the course configuration. You can still edit the list of authors for this submissions, for example when students made a mistake during the submission.

The original *submitter* of the solution is stated separately in the dialogue. Submitters automatically become authors. Students can also add notes to their submission.

The *file upload* by the students is available for direct download. This is especially needed when having text or PDF document as solution attachment.

When code compilation / validation / full test is activated for this assignment, then the console output of all these steps is shown in the submission details. Furthermore, the exit code of the [[validation / full test script|Validators]] is shown.

The choice of a *grading* is offered according to the *grading scheme* being configured for the particular assignment. The *grading notes* are shown in the student frontend, together with the grade, when the submission is closed (see [[state model|Submission States]]). The *grading file* is also offered after closing, and may - for example - contain some explanaory template solution or a manually annotated version of the student file upload.

The radio buttons at the bottom of the page allow to mark the submission as **non-graded** or **graded**.

### Informing the students

When all submissions are finally graded, it is time to release the information to the students. In order to this, mark on the overview page all finished submissions. This can be easily done by using the filters on the right side and the 'mark all' checkbox in the upper left corner. The choose the action 'Close graded submissions + send notification'.

### Get grade overview

If you want to have a course-level overview of all student results so far, use the *grading table* overview. It is available as action in the *Courses* section of the teacher backend.