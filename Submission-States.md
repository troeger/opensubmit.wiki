A student submission can be in different states. Each of the states is represented in a different way in student frontend and the teacher backend. For more details about the student code validation concept, please check the [[user manual|User Manual]]. 

The internal states are represented in different ways to frontend and backend users:

Internal name|Student Frontend|Teacher Backend
-------------|----------------|-----------------
RECEIVED|Received|Received
SUBMITTED|Waiting for grading|Submitted
WITHDRAWN|Withdrawn|Withdrawn
TEST_COMPILE_PENDING|Waiting for compilation test|Compilation test pending
TEST_COMPILE_FAILED|Compilation failed|Compilation test failed
TEST_VALIDITY_PENDING|Waiting for validation test|Validity test pending
TEST_VALIDITY_FAILED|Validation failed|Validity test failed
TEST_FULL_PENDING|Full test pending|Waiting for grading
TEST_FULL_FAILED|Waiting for grading|All but full test passed, grading pending
SUBMITTED_TESTED|Waiting for grading|All tests passed, grading pending
GRADING_IN_PROGRESS|Waiting for grading|Grading not finished
GRADED|Waiting for grading|Grading finished
CLOSED|Graded|Closed, student notified
CLOSED_TEST_FULL_PENDING|Graded|Closed, full test pending

**RECEIVED**: The submission is currently uploaded, some internal processing still takes place.

**SUBMITTED**: The submission is completely uploaded. If code validation is configured, the state will directly change to TEST_COMPILE_PENDING or TEST_VALIDITY_PENDING.

**WITHDRAWN**: The submission was withdrawn by the student before the deadline. No further automated action will take place with this submission.

**TEST_COMPILE_PENDING**: The submission is waiting to be test-compiled on one of the test machines. The submission remains in this state until some test compilation result was sent from the test machines.

**TEST_COMPILE_FAILED**: The compilation of the student sources on the test machine failed. No further automated action will take place with this submission. The students get informed by eMail.

**TEST_VALIDTY_PENDING**: The submission is waiting to be validated with the [[validator script|Validators]] on one of the test machines. The submission remains in this state until some validation result was sent from the test machines.

**TEST_VALIDTY_FAILED**: The validation of the student sources on the test machine failed. No further automated action will take place with this submission. The students get informed by eMail.

**TEST_FULL_PENDING**: The submission is waiting to be checked with the full test [[script|Validators]] on one of the test machines. The submission remains in this state until some result was sent from the test machines.

**TEST_FULL_FAILED**: The (compilation and) validation of the student sources on the test machine worked, only the full test failed. No further automated action will take place with this submission.

**SUBMITTED_TESTED**: The compilation (if configured) and the validation and the full test (if configured) of the submission were successful. No further automated action will take place with this submission.

**GRADING_IN_PROGRESS**: Some grading took place in the teacher backend, and the submission was explicitly marked with 'grading not finished'. This allows correctors to have multiple runs over the submissions and see which of the submissions were already investigated.

**GRADED**: Some grading took place in the teacher backend, and the submission was explicitly marked with 'grading not finished'. This allows correctors to have multiple runs over the submissions and see which of the submissions were already investigated.

**CLOSED**: The submission is closed, meaning that in the teacher backend, the submission was marked as closed to trigger the student notification for their final assignment grades. Students are notified by eMail.

**CLOSED_TEST_FULL_PENDING**: The submission is closed, but marked for another full test run. This is typically used to have some post-assignment analysis of student submissions by the help of full test scripts. Students never get any notification about this state.

