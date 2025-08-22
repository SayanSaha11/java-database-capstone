## Admin User Stories :

User Story 1

Title:
As an admin, I want to log into the portal with my username and password, so that I can securely manage the platform.

Acceptance Criteria:

The system should authenticate the admin using a valid username and password.

The admin should be redirected to the dashboard upon successful login.

Invalid credentials should display an error message without granting access.

Priority: High
Story Points: 3
Notes:

Consider implementing password encryption and multi-factor authentication in the future.

User Story 2

Title:
As an admin, I want to log out of the portal, so that I can protect system access from unauthorized users.

Acceptance Criteria:

The admin should be able to log out with a single click.

The system should clear the active session after logout.

After logout, the admin should be redirected to the login page.

Priority: High
Story Points: 2
Notes:

Ensure session timeout is handled automatically after inactivity.

User Story 3

Title:
As an admin, I want to add doctors to the portal, so that they can be part of the system and manage appointments.

Acceptance Criteria:

The system should allow the admin to enter doctor details (name, specialization, contact info, etc.).

A new doctor profile should be saved and visible in the portal.

The system should validate required fields before saving.

Priority: High
Story Points: 5
Notes:

Duplicate doctor profiles should be avoided by checking unique identifiers (e.g., email or license number).

User Story 4

Title:
As an admin, I want to delete a doctor’s profile from the portal, so that I can remove inactive or incorrect records.

Acceptance Criteria:

The admin should be able to select a doctor profile and delete it.

The system should ask for confirmation before deletion.

The deleted profile should no longer appear in the doctor list.

Priority: Medium
Story Points: 3
Notes:

Consider implementing a "soft delete" feature to retain history in the database.

User Story 5

Title:
As an admin, I want to run a stored procedure in MySQL CLI to get the number of appointments per month, so that I can track usage statistics.

Acceptance Criteria:

The stored procedure should return the count of appointments grouped by month.

The result should display correctly in the MySQL CLI.

The stored procedure should handle edge cases like months with zero appointments.

Priority: Medium
Story Points: 5
Notes:

Future enhancement: Automate the report generation and display it on the admin dashboard.

## Patient User Stories :

User Story 1

Title:
As a patient, I want to view a list of doctors without logging in, so that I can explore options before registering.

Acceptance Criteria:

The system should display the list of available doctors with their details (name, specialization, availability).

Patients should be able to browse this list without requiring login.

Sensitive data (contact info, etc.) should remain hidden until registration.

Priority: High
Story Points: 3
Notes:

Include search and filter options (e.g., by specialization or location) as a future enhancement.

User Story 2

Title:
As a patient, I want to sign up using my email and password, so that I can book appointments.

Acceptance Criteria:

The system should allow patient registration with a valid email and password.

The system should verify unique emails before registration.

A confirmation message should appear after successful signup.

Priority: High
Story Points: 3
Notes:

Future enhancement: Email verification and password strength validation.

User Story 3

Title:
As a patient, I want to log into the portal, so that I can manage my bookings.

Acceptance Criteria:

Patients should be able to log in using their registered email and password.

Incorrect credentials should show an error message.

Upon successful login, patients should be redirected to their dashboard.

Priority: High
Story Points: 3
Notes:

Implement session management for security.

User Story 4

Title:
As a patient, I want to log out of the portal, so that I can secure my account after use.

Acceptance Criteria:

Patients should be able to log out with a single click.

The system should end the active session immediately after logout.

After logout, patients should be redirected to the homepage or login screen.

Priority: High
Story Points: 2
Notes:

Ensure session timeout occurs automatically after inactivity.

User Story 5

Title:
As a patient, I want to log in and book an hour-long appointment with a doctor, so that I can consult with them for my health concerns.

Acceptance Criteria:

Patients should be able to select a doctor and choose an available time slot.

Appointment booking should be limited to 1-hour slots.

Confirmation of the booked appointment should be displayed and stored in the system.

Priority: High
Story Points: 5
Notes:

Double-booking of the same slot must be prevented.

Future enhancement: Enable rescheduling and cancellation options.

User Story 6

Title:
As a patient, I want to view my upcoming appointments, so that I can prepare accordingly.

Acceptance Criteria:

The system should display a list of all future appointments for the logged-in patient.

Appointment details should include doctor name, date, and time.

Cancelled or past appointments should not appear in the upcoming list.

Priority: Medium
Story Points: 3
Notes:

Add reminders (email/SMS/notification) in future iterations.

## Doctor User Stories :

User Story 1

Title:
As a doctor, I want to log into the portal, so that I can manage my appointments.

Acceptance Criteria:

The doctor should be able to log in with valid credentials.

On successful login, the system should redirect the doctor to their dashboard.

Incorrect credentials should display an error message.

Priority: High
Story Points: 3
Notes:

Consider adding two-factor authentication for additional security.

User Story 2

Title:
As a doctor, I want to log out of the portal, so that I can protect my data.

Acceptance Criteria:

The doctor should be able to log out easily from the portal.

The system should end the active session immediately.

After logout, the doctor should be redirected to the login page.

Priority: High
Story Points: 2
Notes:

Automatic session timeout should be implemented for inactive sessions.

User Story 3

Title:
As a doctor, I want to view my appointment calendar, so that I can stay organized.

Acceptance Criteria:

The system should display an appointment calendar with all upcoming bookings.

Appointments should be shown with details like patient name, date, and time.

The calendar should allow daily, weekly, and monthly views.

Priority: High
Story Points: 5
Notes:

A color-coded calendar view could improve readability.

User Story 4

Title:
As a doctor, I want to mark my unavailability, so that patients can only book available slots.

Acceptance Criteria:

The doctor should be able to block specific dates and time slots.

Blocked slots should not appear in the patient’s available booking options.

The system should save unavailability settings and apply them consistently.

Priority: High
Story Points: 5
Notes:

Consider adding recurring unavailability (e.g., every Sunday).

User Story 5

Title:
As a doctor, I want to update my profile with specialization and contact information, so that patients have up-to-date information.

Acceptance Criteria:

The system should allow doctors to update fields like specialization, qualifications, and contact info.

Updated details should reflect immediately in the patient portal.

Validation should ensure only correct data formats are saved.

Priority: Medium
Story Points: 3
Notes:

Profile picture upload can be added later.

User Story 6

Title:
As a doctor, I want to view patient details for my upcoming appointments, so that I can be prepared.

Acceptance Criteria:

The system should display patient details (name, reason for visit, medical notes if provided) for each appointment.

Only authorized doctors should be able to view their assigned patient details.

Details should be accessible from both the appointment list and calendar view.

Priority: High
Story Points: 4
Notes:

Consider adding past visit history for better context in future updates.
