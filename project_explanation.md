# Department Attendance and Academic Monitoring System

## 1. Project Overview
The "Department Attendance and Academic Monitoring System" is a centralized, full-stack web application designed specifically for college departments to manage, track, and monitor student attendance. In many colleges, attendance is still handled manually using paper registers, which leads to calculation errors, proxy attendance, and delayed reporting. This system digitizes the entire process, providing a secure platform where faculty can easily log daily attendance and the Head of Department (HOD) can monitor academic discipline in real-time.

## 2. Objectives
* **Automate Attendance Tracking:** Replace manual paper registers with a fast, digital system.
* **Ensure Data Security & Integrity:** Prevent proxy attendance and unauthorized data manipulation.
* **Improve Communication:** Keep parents actively informed about their child's academic discipline through automated alerts.
* **Provide Actionable Analytics:** Equip the HOD with instant, department-wide reports to identify students with critically low attendance.

## 3. Users and Roles
The system operates on strict role-based access control:
* **HOD (Administrator):** Has complete control over the system. The HOD creates user accounts, assigns subjects to faculty, and views comprehensive department reports.
* **Faculty:** Logs into the system to view their assigned subjects and classes, and marks daily student attendance.
* **Students:** Have restricted access. **Students cannot view or access attendance records.** They can only log in to view basic profile details or general academic notices. 
* **Parents:** Do not have login access. They are passive users who receive automated notifications when their child is marked absent.

## 4. System Workflow
1. **Setup:** The HOD logs in and creates the master records for all students and faculty members.
2. **Assignment:** The HOD assigns specific subjects and classes to the respective faculty members.
3. **Daily Operations:** Faculty members log in using OTP authentication, select their assigned subject/class, and mark the day's attendance.
4. **Data Storage:** The attendance data is instantly and securely saved in the PostgreSQL database.
5. **Notification:** If a student is marked absent, the backend automatically triggers an alert to the parent's registered contact details.
6. **Monitoring:** The HOD can access the dashboard at any time to generate reports and monitor department-wide attendance trends.

## 5. Main Modules
* **Authentication and Role-Based Login:** Ensures secure access via OTP and directs the HOD, Faculty, and Students to their specific dashboards, preventing unauthorized access to attendance data.
* **Student Management:** Used by the HOD to add, update, or remove student details (Roll No, Name, Parent Contact).
* **Faculty Management:** Used by the HOD to manage faculty profiles and their subject allocations.
* **Attendance Management:** The core module where faculty mark daily attendance and the system computes attendance percentages.
* **Parent Notification:** A background service that automatically dispatches absence alerts to parents.
* **HOD Dashboard and Reports:** An analytics module that generates class-wise, subject-wise, and individual attendance reports for the HOD.

## 6. Database Design
The PostgreSQL database is normalized to ensure data integrity. Key tables include:
* **`users`:** Stores login credentials, passwords (hashed), and roles (HOD, Faculty, Student) for access control.
* **`students`:** Stores student information (Roll No, Name, Batch, Parent Email/Phone). Linked to the `users` table.
* **`faculty`:** Stores faculty details (ID, Name, Designation, Contact). Linked to the `users` table.
* **`subjects`:** Stores subject codes, names, and credit hours.
* **`attendance`:** The core transaction table storing the Date, Student ID, Subject ID, Faculty ID, and Status (Present/Absent).
* **`notifications`:** Logs all absence alerts sent to parents, including timestamp and delivery status.
* **`otp_verification`:** A temporary table storing generated OTPs and expiration times for secure 2FA login.

## 7. Key Features
* **Role-Based Login & OTP Authentication:** Highly secure login process ensuring data is only accessed by authorized personnel.
* **HOD-Controlled Data Entry:** Centralized data management prevents duplicate or unauthorized user creation.
* **Faculty Attendance Entry:** A clean, intuitive UI for teachers to quickly mark attendance without wasting class time.
* **Automatic Parent Absence Alert:** Immediate communication to parents, bridging the gap between college and home.
* **Restricted Student Access:** Strictly enforces the rule that students cannot view attendance records.
* **Class-Wise Reports & Low Attendance Monitoring:** Automatically highlights students who fall below the mandatory college attendance threshold.

## 8. Why this project is useful for the department
This project replaces an outdated manual process with a fast, reliable digital solution. It significantly reduces the administrative workload on faculty members, allowing them to focus on teaching rather than compiling end-of-month attendance sheets. For the HOD, it provides a transparent, bird's-eye view of department discipline, making it easy to take timely action on chronic absenteeism. Overall, it improves accountability and streamlines department operations.

## 9. Future Scope
* **Biometric or RFID Integration:** Connecting the web application with hardware scanners for automatic, zero-touch attendance capture.
* **Internal Assessment Module:** Expanding the system to track internal marks and generate complete academic report cards.
* **Timetable Management:** Adding an automated scheduling feature to manage college timetables and prevent class clashes.
* **Mobile Application:** Developing a dedicated mobile app version for faculty to mark attendance directly from their phones.

## 10. Presentation Summary (1-Minute Pitch)
"Good morning everyone. Our project is the 'Department Attendance and Academic Monitoring System,' a full-stack web application built using Django and PostgreSQL. We developed this system to solve the problem of manual, paper-based attendance tracking in our department. 

The system features strict role-based access. The HOD completely manages the department data, and Faculty members mark daily attendance. A key security requirement we implemented is that students are completely restricted from viewing attendance records. The most impactful feature of our project is the automated notification system—if a student is marked absent, their parents receive an immediate alert. 

By digitizing this workflow, our system ensures data accuracy, reduces administrative workload for our teachers, and helps the department closely monitor academic discipline. Thank you."
