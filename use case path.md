STUDENT 2 – DAY 3: USE CASE PATHS

Project: Job Application and Interview Scheduler

1. Valid Path – Create Application
1. Enter Candidate ID (C101).
2. Enter Job ID (J101).
3. System checks whether both records exist.
4. System generates Application ID (A101).
5. Application is saved with status Applied.
6. Success message is displayed.

2. Invalid Path – Missing Candidate
1. Enter an invalid Candidate ID.
2. Enter a valid Job ID.
3. System checks the records.
4. Candidate is not found.
5. Application is rejected.
6. Error message is displayed.

3. Invalid Path – Duplicate Application
1. Enter an existing application ID.
2. System checks the ID.
3. Duplicate ID is detected.
4. Application is rejected.
5. Existing data remains unchanged.

4. Invalid Path – Interview Slot Conflict
1. Select an interviewer.
2. Enter an already-booked time slot.
3. System checks existing interviews.
4. Conflict is detected.
5. Booking is rejected.

Conclusion: Valid operations are accepted, while invalid operations are rejected with proper error messages.
