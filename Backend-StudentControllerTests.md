In the namespace 'test', tests the functionality contained within the StudentController program  
# Functions  
### public void AddStudent()  
**Code Tested**:  
1. RemoveStudent(StudentDTO student)  
2. AddStudent(StudentDTO student)  

Gets a group of test students and sets the controller. Removes pre-existing students and attempts to add the previously indicated test students.  
### public void RemoveStudent()  
**Code Tested**:  
1. RemoveStudent(StudentDTO student)  
2. AddStudent(StudentDTO student)  

Gets test students and sets the controller. Removes pre-existing students, refreshes the Student DTO with new students, and attempts to remove individually     
### public void GetStudent()  
**Code Tested**:  
1. AddStudent(StudentDTO student)  
2. RemoveStudent(StudentDTO student)  
3. GetStudentAPI(StudentDTO student)  

Gets a test student and sets the controller. Attempts to retrieve a student before being added, looking for failure. Then adds the student and attempts to get again, looking for success. Finally, the test database is cleaned.  
### public void AddAndLoginStudent()  
**Code Tested**:  
1. AddStudent(List StudentDTO students)  
2. LoginStudent(List StudentDTO students)  
3. RemoveStudent(List StudentDTO students)  

Creates students and sets the controller. Adds a student, and then attempts to add the same student again expecting failure. Then attempt to login the student ensuring proper credential transfer. Finally, the database is cleaned  