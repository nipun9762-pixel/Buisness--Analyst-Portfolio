Functional Requirements Document (FRD)
Project: Class Management System
Version: 1.0 | Status: Baseline draft
1. Purpose
This FRD translates the approved business requirements into observable system behaviours. Each requirement should be testable and traceable to one or more business requirements.
2. Actors
- Guest: Unauthenticated visitor; can view public class catalogue and register/login.
- Student: Authenticated user; can enrol, upload payment evidence, track status and access approved class materials.
- Teacher: Authenticated privileged user; can manage classes, review payments and manage learning materials.
3. Functional requirements
3.1 Account and authentication
ID	Requirement	Priority	Related BR
FR-001	The system shall allow a guest to register using required details such as name, email and password.	Must	BR-01
FR-002	The system shall validate required fields and enforce a unique email address.	Must	BR-01
FR-003	The system shall store passwords using a secure one-way password hash.	Must	BR-01
FR-004	The system shall authenticate users using their registered credentials.	Must	BR-01
FR-005	The system shall redirect users to role-appropriate dashboards after login.	Must	BR-01
FR-006	The system shall allow users to log out and invalidate the active session.	Must	BR-01
FR-007	The system shall prevent students from accessing teacher-only pages and actions.	Must	BR-01
3.2 Class catalogue and enrolment
ID	Requirement	Priority	Related BR
FR-008	The system shall display active classes as cards with title, description, fee and relevant schedule details.	Must	BR-02
FR-009	The system shall allow an authenticated student to select an active class.	Must	BR-03
FR-010	The system shall create an enrolment record linked to the student and class.	Must	BR-03
FR-011	The system shall prevent duplicate active enrolments for the same student and class/payment period.	Should	BR-03
FR-012	The system shall display the student's enrolment and payment status.	Should	BR-11
3.3 Payment evidence submission and review
ID	Requirement	Priority	Related BR
FR-013	The system shall allow a student to upload a payment slip for a selected enrolment.	Must	BR-04
FR-014	The system shall accept only configured file formats (initially JPG, JPEG, PNG and PDF) and enforce a configurable size limit.	Must	BR-04
FR-015	The system shall store uploaded files under generated filenames and associate them with the enrolment and submitting student.	Must	BR-04
FR-016	The system shall set a newly submitted payment to Pending.	Must	BR-04
FR-017	The teacher dashboard shall list pending payment submissions.	Must	BR-05
FR-018	The teacher shall be able to view the payment slip and relevant student/class details.	Must	BR-05
FR-019	The teacher shall be able to approve a pending payment.	Must	BR-06
FR-020	The teacher shall be able to reject a pending payment and enter a rejection reason.	Must	BR-06
FR-021	The system shall record the reviewer, decision and decision timestamp.	Should	BR-12
FR-022	The system shall prevent a student from changing a payment decision.	Must	BR-06
3.4 Class access and materials
ID	Requirement	Priority	Related BR
FR-023	The system shall grant access to a class only when the student has an approved payment for that class/enrolment.	Must	BR-07
FR-024	The system shall deny access for Pending, Rejected, inactive or unrelated enrolments.	Must	BR-07
FR-025	The teacher shall be able to upload class recordings, tutorials, papers and other configured material types.	Must	BR-09
FR-026	The teacher shall be able to edit material metadata and replace a resource file where permitted.	Must	BR-09
FR-027	The teacher shall be able to delete or archive a learning material.	Must	BR-09
FR-028	An authorised student shall be able to list and open materials belonging to an approved class.	Must	BR-10
FR-029	The system shall check access permissions on the server for every protected file request.	Must	BR-07, BR-10
3.5 Teacher class administration
ID	Requirement	Priority	Related BR
FR-030	The teacher shall be able to create a class with title, description, fee and optional schedule/thumbnail fields.	Must	BR-08
FR-031	The teacher shall be able to edit class details.	Must	BR-08
FR-032	The teacher shall be able to deactivate or soft-delete a class.	Must	BR-08
FR-033	The system shall show only active classes in the student-facing catalogue.	Must	BR-08
FR-034	The teacher dashboard shall show class and payment-management summaries.	Should	BR-05, BR-08
4. Non-functional requirements
ID	Category	Requirement
NFR-01	Security	Use password_hash/password_verify and secure session handling.
NFR-02	Security	Enforce role-based access control on the server, not only by hiding UI elements.
NFR-03	Security	Use prepared statements for all database operations.
NFR-04	Security	Validate and authorise every upload, download, update and delete request.
NFR-05	Security	Protect state-changing requests against CSRF and escape output to reduce XSS risk.
NFR-06	Performance	Common dashboard pages should load within an agreed target under expected concurrent use; baseline target: 3 seconds on typical broadband.
NFR-07	Usability	The interface shall be responsive on desktop, tablet and mobile browsers.
NFR-08	Reliability	Failed uploads or database operations shall show a clear error and must not create partially approved records.
NFR-09	Maintainability	Separate presentation, application logic and data access as practical within the PHP project.
NFR-10	Auditability	Store created/updated timestamps and payment decision metadata.
NFR-11	Compatibility	Support current major desktop and mobile browsers.
NFR-12	Backup	Database and uploaded files shall be included in a defined backup process.
5. Key data entities
- User: user_id, full_name, email, password_hash, role, status, created_at.
- Class: class_id, title, description, fee, schedule, thumbnail_path, status, created_at, updated_at.
- Enrolment: enrolment_id, student_id, class_id, enrolment_status, created_at.
- Payment: payment_id, enrolment_id, slip_path, amount, status, submitted_at, reviewed_by, reviewed_at, rejection_reason.
- Material: material_id, class_id, title, description, material_type, file_path/url, uploaded_by, created_at, updated_at, status.
6. Important state model
Payment: Pending → Approved OR Pending → Rejected. A rejected submission may be followed by a new submission; do not silently overwrite the historical decision.

Enrolment access: Awaiting Payment → Pending Review → Active (after approval) OR Payment Rejected. Access is derived from the approved payment state and active class status.
7. Error and exception handling
- Invalid credentials: show a generic authentication error.
- Duplicate email: ask user to use another email or recover the existing account.
- Invalid/oversized file: reject upload and explain accepted formats/size.
- Upload failure: retain the previous state and allow retry.
- Already-reviewed payment: prevent a second decision unless a specifically authorised reversal process is implemented.
- Unauthorised class/material request: return an access-denied response without exposing the file path.
- Inactive class: prevent new enrolment; existing access follows the business owner's confirmed policy.
