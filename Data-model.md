# ER Diagram
![image](https://user-images.githubusercontent.com/47561214/208894408-521c0c7e-e629-4b0b-a4ad-0d38a23050a5.png)

# Entities description 
* A one-to-many relationship between Student and Enrollment entities. A student can be enrolled in any number of courses.
* A one-to-many relationship between Course and Enrollment entities. A course can have any number of students enrolled in it.
* There's a one-to-zero-or-one relationship between the Instructor and the OfficeAssignment entities. An office assignment only exists in relation to the instructor it's assigned to, and therefore its primary key is also its foreign key to the Instructor entity. 
* The Instructor entity has a nullable OfficeAssignment navigation property (because an instructor might not have an office assignment), and the OfficeAssignment entity has a non-nullable Instructor navigation property (because an office assignment can't exist without an instructor -- InstructorID is non-nullable). When an Instructor entity has a related OfficeAssignment entity, each entity will have a reference to the other one in its navigation property.
* The course entity has a foreign key property DepartmentID which points to the related Department entity and it has a Department navigation property.
* There's a many-to-many relationship between the Student and Course entities, and the Enrollment entity functions as a many-to-many join table with payload in the database. "With payload" means that the Enrollment table contains additional data besides foreign keys for the joined tables (in this case, a primary key and a Grade property).
* The AspNetUser table is used to persist information about the User, including username and password, as well as their demographics.
* The AspNetRole table is used to store information regarding application roles. A user gets assigned to one or more roles by which the user is granted access rights. By assigning a user to a role, the user immediately gets all the access rights defined for that role.

***
### Person
Contains data about person  
id - a person's id  
LastName - person's last name  
FirstName- person's first name  
HireDate- instructors hire date, null for a student  
EnrollmentDay - student's hire date, null for an instructor  
Discriminator - "Student" or "Instructor"  

***
### Course
Contains data about course, its title and credits and department it belongs to  
CourseId - a course id  
Title- course title  
Credits- how many credits the course has  
DepartmentId- department id to which course belongs to  

***
### Department
Contains data about the department  
DepartmentId - a department id  
Name - department name  
Budget - budget the department has  
StartDate - the date when the department starts working  
InstructorId - instructor Id who is an administrator of this department   
RowVersion- it is a sequential number that's incremented each time the row is updated. Used in **detecting concurrency conflicts**  

***
### Enrollment
Join table for students and courses they are enrolled in  
CourseId - a course id  
StudentId- a person id  
Grade - the grade that student received  

***
### CourseAssignment  
Join table for instructors and courses they are assigned to    
CourseId - a course id  
InstructorId- a person id  

***
### OfficeAssignment  
Join table for instructors and location they are assigned to  
InstructorId- a person id  
Location - location to which instructor is assigned  
