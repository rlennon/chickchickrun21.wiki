## Relational Database Diagram/Schema
![DB Schema](https://dbdesigner.page.link/D35PKe7mG4VMddm67) : _if the above image is not accessible, please review it here: https://dbdesigner.page.link/D35PKe7mG4VMddm67_

This schema shown the relations between different entities: tables "Users", "Courses", "UserCourses", "UserSkills", "Course_contents".
Table "Users" takes records from registration page - email, password, time the record was created at and a boolean field “email_confirmed” which is set to “false” by default. Only unique email addresses are allowed.  
When registered user filling in the online questionnaire in the "profile" section of the onboarding system, the skills are recorded on the system. A “UserSkills” table has a list of skills saved in to the table by using user’s id and skill ids and their entered values: 0 for no check, 1 for check.
When the page is loaded it reads current user skills from “UserSkills” table and selects appropriate skills for the logged user.
The "UserCourses" page has a list of courses, when the page is loaded it selects appropriate courses for the logged user. It has a "completed_at" field which saves the user promise that they have studied the whole of the course.
The CourseContent” table contains the records of the content of the course (text and images).
	

