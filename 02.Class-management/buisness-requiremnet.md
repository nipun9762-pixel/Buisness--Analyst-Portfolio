Business Requirements Document (BRD)
Project: Class Management System (CMS)
Version: 1.0 | Status: Baseline draft for stakeholder validation
1. Purpose
This BRD defines the business need, objectives, scope, stakeholders, high-level requirements, constraints and success criteria for the proposed CMS. It is the business-level agreement from which detailed functional requirements and design will be derived.
2. Current business situation
Class administration is performed through separate communication and file-sharing activities. Student details, class selections, payment evidence, payment decisions and learning resources may be spread across messages, spreadsheets and storage locations. This makes it difficult to maintain a single reliable view of each student's access status and class participation.
3. Business problem
The absence of a centralised workflow increases manual effort, slows payment confirmation, creates a risk of granting access inconsistently and makes class materials harder to organise and maintain.
4. Business objectives and expected benefits
ID	Objective	Expected benefit
BO-01	Centralise student accounts	Consistent student identity and access
BO-02	Centralise class discovery and enrolment	Clear class selection and enrolment records
BO-03	Digitise payment evidence submission	Less fragmented payment communication
BO-04	Provide a teacher verification queue	Faster and more consistent payment decisions
BO-05	Enforce approval-based access	Reduce unauthorised access
BO-06	Centralise learning resources	Easier publishing and student access
BO-07	Enable teacher-managed class cards	Teacher can maintain the catalogue independently
5. Stakeholders
Stakeholder	Interest / responsibility	Influence
Teacher / System Administrator	Owns classes, verifies payments, manages materials and user support	High
Student	Registers, selects classes, submits payment evidence and consumes materials	Medium
Project Owner / Tuition Business Owner	Approves business rules, fees, policies and release scope	High
Developer	Designs, builds, tests and deploys the application	High
Hosting / Infrastructure Provider	Provides runtime, database, storage and availability	Medium
6. Stakeholder map (power-interest)
	High interest	Lower interest
High power	Project Owner, Teacher / System Administrator — manage closely	Hosting Provider — keep satisfied
Lower power	Students — keep informed and gather feedback	External payment provider (future scope) — monitor
7. Business requirements
ID	Business requirement	Priority
BR-01	The system shall provide account registration and secure login for authorised users.	Must
BR-02	Students shall be able to browse the available class catalogue.	Must
BR-03	Students shall be able to select a class and create an enrolment request.	Must
BR-04	Students shall be able to upload payment evidence for a selected enrolment.	Must
BR-05	Teachers shall be able to view payment submissions and inspect the uploaded evidence.	Must
BR-06	Teachers shall be able to approve or reject a payment submission.	Must
BR-07	The system shall grant protected class access only when the relevant enrolment has an approved payment.	Must
BR-08	Teachers shall be able to create, edit, deactivate and manage class cards.	Must
BR-09	Teachers shall be able to upload, update and delete class learning materials.	Must
BR-10	Students with approved access shall be able to view and access materials for their enrolled class.	Must
BR-11	Students shall be able to see the current payment/enrolment status.	Should
BR-12	The system shall retain timestamps and the teacher responsible for payment decisions.	Should
8. Business rules
ID	Rule
RULE-01	A student must be authenticated before submitting an enrolment or payment slip.
RULE-02	A payment submission must be associated with one student enrolment.
RULE-03	A payment submission begins in Pending status.
RULE-04	Only an authorised Teacher can approve or reject a payment.
RULE-05	Only an Approved payment linked to the relevant enrolment grants class access.
RULE-06	Rejected or Pending payments do not grant access.
RULE-07	A rejection should include a reason so the student can correct the issue.
RULE-08	Students may only view their own enrolments and payment statuses.
RULE-09	Students may only view materials for classes to which they have approved access.
RULE-10	Only Teachers can create, edit, deactivate or delete classes and learning materials.
RULE-11	A class with historical enrolments or materials should be deactivated/soft-deleted rather than hard-deleted.
RULE-12	Uploaded files must pass server-side validation before being stored.
9. AS-IS process
1. Student contacts the teacher or receives class information through an external channel.
2. Student chooses a class and asks how to pay.
3. Student transfers payment using an external banking method.
4. Student sends a payment slip through a messaging application or other channel.
5. Teacher manually checks the message and payment evidence.
6. Teacher informs the student whether the payment is accepted.
7. Teacher separately shares class links, recordings, tutorials or papers.
8. Student searches through messages or shared folders to locate materials.
Pain points: duplicated communication, scattered evidence, manual status tracking, delayed confirmation, inconsistent access control and fragmented learning resources.
10. TO-BE process
1. Student registers and logs in to CMS.
2. Student browses class cards and selects a class.
3. System creates an enrolment with payment status Pending.
4. Student uploads payment evidence against that enrolment.
5. Teacher opens the pending-payment queue and views the slip.
6. Teacher approves or rejects the submission, recording a decision and timestamp.
7. If approved, the system changes the enrolment access state and permits access to that class.
8. If rejected, the system records a reason and keeps access blocked; student may submit corrected evidence.
9. Teacher manages class cards and publishes learning materials from the dashboard.
10. Approved students access the materials from their class dashboard.
11. Constraints and dependencies
- The first release uses PHP and MySQL with browser-based HTML/CSS/JavaScript.
- A web server must support the selected PHP version and database.
- File storage capacity and upload limits depend on hosting.
- Email/SMS notifications are not assumed in the baseline release.
- Business owner must confirm fees, payment periods, accepted slip formats and retention policy.
12. Acceptance at business level
The solution is acceptable when a student can complete the enrolment and payment-evidence journey, a teacher can make a traceable decision, access is blocked until approval, and the teacher can publish materials that approved students can access.
