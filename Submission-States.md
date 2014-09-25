A student submission can be in different states. Each of the states is represented in a different way in student frontend and the teacher backend. For more details about the student code validation concept, please check the [[user manual|User Manual]].

Description|Internal name|Student Frontend|Teacher Backend
-----------|-------------|----------------|-----------------
The submission is currently uploaded, some internal processing still takes place.|RECEIVED|Received|Received
The submission is completely uploaded. If code validation is configured, the state will directly change to TEST_COMPILE_PENDING or TEST_VALIDITY_PENDING.|SUBMITTED|Waiting for grading|Submitted
The submission was withdrawn by the student before the deadline. No further automated action will take place with this submission.|WITHDRAWN|Withdrawn|Withdrawn
The submission is waiting to be test-compiled on one of the test machines. The submission remains in this state until some test compilation result was sent from the test machines.|TEST_COMPILE_PENDING|Waiting for compilation test|Compilation test pending
The compilation of the student sources on the test machine failed. No further automated action will take place with this submission. The students get informed by eMail.|TEST_COMPILE_FAILED|Compilation failed|Compilation test failed
The submission is waiting to be validated with the [[validator script|Validators]] on one of the test machines. The submission remains in this state until some validation result was sent from the test machines.|TEST_VALIDITY_PENDING|Waiting for validation test|Validity test pending
The validation of the student sources on the test machine failed. No further automated action will take place with this submission. The students get informed by eMail.|TEST_VALIDITY_FAILED|Validation failed|Validity test failed
The submission is waiting to be checked with the full test [[script|Validators]] on one of the test machines. The submission remains in this state until some result was sent from the test machines.|TEST_FULL_PENDING|Full test pending|Waiting for grading
The (compilation and) validation of the student sources on the test machine worked, only the full test failed. No further automated action will take place with this submission.|TEST_FULL_FAILED|Waiting for grading|All but full test passed, grading pending
The compilation (if configured) and the validation and the full test (if configured) of the submission were successful. No further automated action will take place with this submission.|SUBMITTED_TESTED|Waiting for grading|All tests passed, grading pending
Some grading took place in the teacher backend, and the submission was explicitly marked with 'grading not finished'. This allows correctors to have multiple runs over the submissions and see which of the submissions were already investigated.|GRADING_IN_PROGRESS|Waiting for grading|Grading not finished
Some grading took place in the teacher backend, and the submission was explicitly marked with 'grading finished'. Students are still **not notified** when submissions enter this state.|GRADED|Waiting for grading|Grading finished
The submission is closed, meaning that in the teacher backend, the submission was marked as closed to trigger the student notification for their final assignment grades. Students are notified by eMail.|CLOSED|Graded|Closed, student notified
The submission is closed, but marked for another full test run. This is typically used to have some post-assignment analysis of student submissions by the help of full test scripts. Students never get any notification about this state.|CLOSED_TEST_FULL_PENDING|Graded|Closed, full test pending


