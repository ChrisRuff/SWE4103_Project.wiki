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
### public void RemoveClassFromStudent()  
**Code Tested**:  
1. RemoveStudent(string email)  
2. AddStudent(StudentDTO student)  
3. RemoveClass(string name)  
4. MakeClassAPI(ClassDTO class)  
5. AddClass(StudentDTO student)  
6. GetStudentAPI(StudentSTO student)  
7. RemoveClassFromStudent(StudentDTO student)  
8. RemoveStudent(StudentDTO student)  
9. RemoveClassAPI(ClassDTO class)  

Get a test student and a test class and set the corresponding controllers. Ensure the student is not already in the database, and then add, expecting success. Repeat this set of actions for the created class. Now add this class to the created student, expecting success. Retrieve this student object and ensure the specified length for their class list is equal to one, as only the class recently created and added should be present. Now attempt to utilize the remove class from student functionality, expecting true as a resultant response. Finally cleanup by removing the created test student and class   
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