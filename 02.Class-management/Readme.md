
Class Management System 
1. Project summary

   
The Class Management System is a web-based platform for managing tuition classes, student enrolments, manual payment verification and learning-material distribution. It is intended to replace fragmented, manual administration with a single controlled workflow.

Proposed technology: HTML5, CSS3, JavaScript, PHP and MySQL.
Primary user roles: Student and Teacher.
System type: Responsive web application.


2. Business problem
The current process depends on students contacting the teacher, submitting payment evidence through separate communication channels, waiting for manual confirmation and receiving learning materials through scattered channels. This creates avoidable administrative effort and makes it difficult to maintain a reliable record of class enrolments, payment decisions and resource availability.


4. Business objectives
- Provide one registration and login point for students and teachers.
- Let students discover available classes and request enrolment.
- Capture payment-slip evidence against a specific class enrolment.
- Give teachers a queue to review, approve or reject payment submissions.
- Grant class access only after payment approval.
- Let teachers publish, update and remove recordings, tutorials, papers and other class resources.
- Let teachers create, edit, deactivate or delete class cards.
- Maintain traceable records of payment decisions and enrolment status.

  
4. Scope
   
In scope
- Account registration, login and logout.
- Role-based access control (Student / Teacher).
- Class catalogue displayed as cards.
- Student class selection/enrolment.
- Payment-slip upload and status tracking.
- Teacher payment review with slip preview.
- Approval/rejection and optional rejection reason.
- Class access control based on approved enrolment.
- Upload, list, edit and delete class materials.
- Teacher class-card management.
- Basic notifications/status messages within the application.
- Audit timestamps and ownership checks.

  
Out of scope for initial release

- Online payment-gateway integration.
- Automatic bank-statement reconciliation.
- Live video conferencing.
- Automated attendance tracking.
- Parent accounts and multi-branch administration.
- Subscription billing and automated recurring payments.
- Native Android/iOS applications.
  
5. Assumptions and decisions
   
1. The initial release has one Teacher role with administrative permissions. Multiple teachers can be introduced later.
2. Payments are made outside the system (for example, bank transfer); the student uploads an image or PDF as evidence.
3. A student submits one payment record for a particular class enrolment and payment period. The exact payment-period model must be confirmed before implementation.
4. Teacher approval is the only event that grants access to the protected class area.
5. Rejected submissions do not grant access. Students may submit a corrected slip after rejection.
6. A class may be marked inactive rather than physically deleted if it has existing enrolments or learning materials.
7. The teacher is responsible for ensuring uploaded material is appropriate and does not expose private information.
8. The system stores files securely and serves them only after authorisation checks.


6. Success measures
   
- Every student enrolment has a clear payment status.
- No student can access protected materials without an approved enrolment.
- Teachers can identify pending payment submissions from one dashboard.
- A teacher can publish or remove a resource without developer assistance.
- Payment decisions and key changes have timestamps and an accountable user.
- Core student and teacher journeys pass the agreed acceptance tests.

  
7. High-level user journeys
   
Student: Register → Login → Browse classes → Select class → Upload payment slip → View pending status → Receive approval → Open class dashboard → Access materials.

Teacher: Login → Review pending payments → View uploaded slip → Approve or reject → Manage classes → Upload and manage learning materials.

8. Risks and controls
Risk	Impact	Recommended control
Forged or unclear payment slips	Incorrect access decision	Teacher review; retain original file; allow rejection reason
Unauthorised material access	Content leakage	Server-side authorisation on every protected request
Malicious file upload	Server compromise	File-type allowlist, size limits, MIME validation, random filenames, storage outside public web root
Accidental class deletion	Loss of records/content	Soft-delete/deactivate classes with dependent records
Duplicate submissions	Confusing review queue	Enforce one active pending submission per enrolment/payment period
Weak passwords	Account compromise	PHP password_hash/password_verify; rate limiting and secure sessions
