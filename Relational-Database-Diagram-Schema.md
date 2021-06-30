## Relational Database Diagram/Schema
![DB Schema](https://dbdesigner.page.link/D35PKe7mG4VMddm67) : _if the above image is not accessible, please review it here: https://dbdesigner.page.link/D35PKe7mG4VMddm67_

This schema shown the relations between different entities: tables "Users", "Courses", "UserCourses", "UserSkills", "Course_contents".
When the page "Users" is loaded it reads current user information from “users” table for the particular user. The "user-courses" page has a list of courses, when the page is loaded it reads current user courses from “user_courses” table by selecting appropriate courses for the logged user.
	

