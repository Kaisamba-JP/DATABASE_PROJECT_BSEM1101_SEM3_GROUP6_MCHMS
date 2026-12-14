Maternal and Child Health Management System (MCHMS) Database
Overview

The Maternal and Child Health Management System (MCHMS) is a healthcare information management system designed to digitize and manage maternal and child health services. 
The database serves as the core backend component of the system and supports patient management, child health monitoring, immunization tracking, appointment scheduling, referrals, emergencies, reminders, 
security controls, and healthcare workflows.

The system is implemented using PostgreSQL and deployed on Supabase, providing a secure and scalable cloud-hosted database environment. 
It is integrated with a desktop application developed using Python and PyQt6 following the Object-Oriented Programming (OOP) paradigm.

Project Objectives
Digitize maternal and child health records.
Replace paper-based health book management.
Improve healthcare data accessibility.
Enhance appointment and vaccination tracking.
Support emergency and referral management.
Improve accountability through audit logging.
Provide secure access to healthcare information.
System Modules
Maternal Health Management
Pregnancy records
Pregnancy history
Antenatal care visits
Preventive services
Delivery records
Postnatal care records
Medical history management
Child Health Management
Child registration
Growth monitoring
Breastfeeding monitoring
HIV-exposed follow-up
Risk assessment tracking
Postnatal child care monitoring
Vaccination Management
Vaccine records
Vaccination schedules
Vaccination tracking
Immunization status monitoring
Appointment Management
Appointment requests
Appointment scheduling
Appointment reassignment
Appointment rescheduling
Arrival code generation
Appointment reminders
Referral and Emergency Management
Emergency case management
Healthcare referrals
Referral hospital management
Emergency response workflows
User and Security Management
User account management
Staff approval workflows
Profile change approvals
Edit code management
Account status management
Audit logging
Activity logging
User Roles
Admin

Responsible for:

Staff approvals
Profile change approvals
Edit/view code approvals
Account management
System settings management
Receptionist

Responsible for:

Patient registration
Appointment scheduling
Reminder management
Arrival code generation
Emergency handling
Health Giver

Includes:

Doctor
Midwife
Nurse
Paediatrician
Community Health Worker

Responsible for:

Patient care
Book management
Appointment management
Referrals
Clinical records
Patient

Responsible for:

Appointment requests
Emergency requests
Viewing personal health records
Receiving notifications and reminders
Database Structure

The database consists of:

39 Tables
5 Views
5 Indexes
6 Stored Procedures
6 Triggers
6 Transactions
Core Database Components
Core Tables
facility
provider_type
contact_person
user_account
patient
child
health_card
Appointment and Communication Tables
appointment_type
appointment_type_provider
appointment
appointment_change
arrival_code
reminder
user_message
Maternal Health Tables
pregnancy
pregnancy_history
medical_history
anc_visit
preventive_service
delivery
postnatal_visit_mother
treatment_record
referral
newborn_assessment
Child Health Tables
child_risk_flag
hiv_exposed_followup
growth_record
breastfeeding_record
postnatal_visit_baby
Vaccination Tables
vaccine
vaccine_schedule
vaccination_record
Security and Administration Tables
audit_log
activity_log
staff_registration_request
edit_code
profile_change_request
account_status_log
system_settings
Database Views

The system includes the following predefined views:

vaccinated_children_view
unvaccinated_children_view
child_vaccination_status_view
upcoming_appointments_view
maternal_summary_view

These views provide simplified access to frequently used information and reporting data.

Indexes

The database includes optimized indexes for improved query performance:

idx_patient_phone
idx_child_patient
idx_appointment_date
idx_appointment_patient
idx_vaccination_child
Stored Procedures

Business processes are automated through stored procedures:

sp_register_patient
sp_book_appointment
sp_generate_arrival_code
sp_approve_staff_registration
sp_approve_profile_change
sp_change_account_status

These procedures perform standardized operations while enforcing system rules and maintaining data consistency.

Database Triggers

Triggers automatically enforce business rules and maintain system integrity:

trg_validate_caregiver_type
trg_audit_log_insert
trg_audit_log_update
trg_account_status_history
trg_profile_change_tracking
trg_appointment_change_tracking
Transaction Processing

The database demonstrates transaction management through:

Transaction 1

Patient Registration

Transaction 2

Appointment Booking

Transaction 3

Vaccination Recording

Transaction 4

Birth Registration

Transaction 5

Emergency Handling

Transaction 6

Appointment Reassignment and Rescheduling

All transactions follow ACID principles to ensure data consistency and reliability.

Security Features
Contact person required for every registered user.
Role-based access control.
Edit code authorization system.
View code authorization system.
Audit logging of critical activities.
Activity logging for user monitoring.
Account approval workflows.
Secure password storage.
Administrative approval processes.
Technologies Used
Backend Database
PostgreSQL
Cloud Hosting
Supabase
Database Features
Tables
Views
Indexes
Stored Procedures
Triggers
Transactions
Constraints
Audit Logs
Activity Logs
Frontend Integration
Python
PyQt6
Object-Oriented Programming (OOP)
System Architecture
PyQt6 Desktop Application
           ↓
        Supabase
           ↓
       PostgreSQL

The desktop application communicates with a PostgreSQL database hosted on Supabase for storage, retrieval, validation, and management of healthcare information.

Future Enhancement Opportunities
Mobile application integration
SMS notifications
Email notifications
Advanced reporting dashboards
Data visualization tools
Multi-facility networking
Offline synchronization support
Real-time analytics
Project Status
Database Design        ✓ Complete
Tables                 ✓ Complete
Views                  ✓ Complete
Indexes                ✓ Complete
Stored Procedures      ✓ Complete
Triggers               ✓ Complete
Transactions           ✓ Complete
PyQt6 GUI              ✓ Complete
Supabase Integration   ✓ Complete
Testing                ✓ Complete
Deployment             ✓ Complete


License MIT License
