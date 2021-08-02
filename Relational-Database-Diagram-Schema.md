## Relational Database Diagram/Schema
[DB Schema](https://dbdesigner.page.link/6xpjijabtmfDgRxu6)

This schema shown the relations between different entities: tables "Users", "Courses", "UserCourses", "UserSkills", "CourseContents".

Table "Users" takes records from registration page - email, password, time the record was created at and a boolean field `email_confirmed` which is set to `false` by default. Only unique email addresses are allowed.  

When registered user filling in the online questionnaire in the "profile" section of the onboarding system, the skills are recorded on the system. A "UserSkills" table has a list of skills saved in to the table by using user’s id and skill ids and their entered values: `0` for no check, `1` for check.
When the page is loaded it reads current user skills from "UserSkills" table and selects appropriate skills for the logged in user.

The "UserCourses" page has a list of courses, when the page is loaded it selects appropriate courses for the logged in user. It has a `completed_at` field which saves the user promise that they have studied the whole of the course. It also has a field `certificate` which allows to save the certificate of completion.

The "CourseContents" table contains the records of the content of the course (text and images).
	

