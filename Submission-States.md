A student submission can be in different states. Each of the states is represented in a different way in student frontend and the teacher backend. For more details about the student code validation concept, please check the [[user manual|User Manual]].

<table>
<tr><th>Description</th><th>Internal name</th><th>Student Frontend</th><th>Teacher Backend</th></tr>

<tr>
<td>The submission is currently uploaded, some internal processing still takes place.</td>
<td>RECEIVED</td>
<td>Received</td>
<td>Received</td>
</tr>

<tr>
<td>The submission is completely uploaded. If code validation is configured, the state will directly change to TEST_COMPILE_PENDING or TEST_VALIDITY_PENDING.</td>
<td>SUBMITTED</td>
<td>Waiting for grading</td>
<td>Submitted</td>
</tr>

<tr>
<td>The submission was withdrawn by the student before the deadline. No further automated action will take place with this submission.</td>
<td>WITHDRAWN</td>
<td>Withdrawn</td>
<td>Withdrawn</td>
</tr>
<tr>

<tr>
<td>The submission is waiting to be test-compiled on one of the test machines. The submission remains in this state until some test compilation result was sent from the test machines.</td>
<td>TEST_COMPILE_PENDING</td>
<td>Waiting for compilation test</td>
<td>Compilation test pending</td>
</tr>

<tr>
<td>The compilation of the student sources on the test machine failed. No further automated action will take place with this submission. The students get informed by eMail.</td>
<td>TEST_COMPILE_FAILED</td>
<td>Compilation failed</td>
<td>Compilation test failed</td>
</tr>

<tr>
<td>The submission is waiting to be validated with the [[validator script|Validators]] on one of the test machines. The submission remains in this state until some validation result was sent from the test machines.</td>
<td>TEST_VALIDITY_PENDING</td>
<td>Waiting for validation test</td>
<td>Validity test pending</td>
</tr>

<tr>
<td>The validation of the student sources on the test machine failed. No further automated action will take place with this submission. The students get informed by eMail.</td>
<td>TEST_VALIDITY_FAILED</td>
<td>Validation failed</td>
<td>Validity test failed</td>
</tr>

<tr>
<td>The submission is waiting to be checked with the full test [[script|Validators]] on one of the test machines. The submission remains in this state until some result was sent from the test machines.</td>
<td>TEST_FULL_PENDING</td>
<td>Full test pending</td>
<td>Waiting for grading</td>
</tr>

<tr>
<td>The (compilation and) validation of the student sources on the test machine worked, only the full test failed. No further automated action will take place with this submission.</td>
<td>TEST_FULL_FAILED</td>
<td>Waiting for grading</td>
<td>All but full test passed, grading pending</td>
</tr>

<tr>
<td>The compilation (if configured) and the validation and the full test (if configured) of the submission were successful. No further automated action will take place with this submission.</td>
<td>SUBMITTED_TESTED</td>
<td>Waiting for grading</td>
<td>All tests passed, grading pending</td>
</tr>

<tr>
<td>Some grading took place in the teacher backend, and the submission was explicitly marked with 'grading not finished'. This allows correctors to have multiple runs over the submissions and see which of the submissions were already investigated.</td>
<td>GRADING_IN_PROGRESS</td>
<td>Waiting for grading</td>
<td>Grading not finished</td>
</tr>

<tr>
<td>Some grading took place in the teacher backend, and the submission was explicitly marked with 'grading finished'. Students are still **not notified** when submissions enter this state.</td>
<td>GRADED</td>
<td>Waiting for grading</td>
<td>Grading finished</td>
</tr>

<tr>
<td>The submission is closed, meaning that in the teacher backend, the submission was marked as closed to trigger the student notification for their final assignment grades. Students are notified by eMail.</td>
<td>CLOSED</td>
<td>Graded</td>
<td>Closed, student notified</td>
</tr>

<tr>
<td>The submission is closed, but marked for another full test run. This is typically used to have some post-assignment analysis of student submissions by the help of full test scripts. Students never get any notification about this state.</td>
<td>CLOSED_TEST_FULL_PENDING</td>
<td>Graded</td>
<td>Closed, full test pending</td>
</tr>


