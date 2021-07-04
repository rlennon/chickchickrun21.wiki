## Relational Database Diagram/Schema
![DB Schema](https://dbdesigner.page.link/D35PKe7mG4VMddm67) : _if the above image is not accessible, please review it here: https://dbdesigner.page.link/D35PKe7mG4VMddm67_

This schema shown the relations between different entities: tables "Users", "Courses", "UserCourses", "UserSkills", "Course_contents".
Table "Users" takes records from registration page - email, password, time the record was created at and a boolean field “email_confirmed” which is set to “false” by default. Only unique email addresses are allowed.  
A The "UserCourses" page has a list of courses, when the page is loaded it selects appropriate courses for the logged user.
	

