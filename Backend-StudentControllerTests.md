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
### public void AddAndGetSeat()  
**Code Tested**:  
1. GetSeatAPI(StudentDTO student)  
2. AddStudent(StudentDTO student)  
3. AddClass(StudentDTO student)  
4. AddSeatAPI(StudentDTO student)  
5. RemoveStudent(StudentDTO student)  
 
Gets a test student and sets the controller. Attempts to retrieve a seat before a student is added, looking for failure. Then adds the student to the database, then adds a class for this student. A seat is added in this class for the student, and then the same seat is also retrieved. In finality, the test database is cleaned up.  
### public void GetStudent()  
**Code Tested**:  
1. AddStudent(StudentDTO student)  
2. RemoveStudent(StudentDTO student)  
3. GetStudentAPI(StudentDTO student)  

Gets a test student and sets the controller. Attempts to retrieve a student before being added, looking for failure. Then adds the student and attempts to get again, looking for success. Finally, the test database is cleaned.  
### public void DisableSeat()  
**Code Tested**:  
1. MakeClassAPI(ClassDTO class)  
2. DisableSeatAPI(ClassDTO class)  
3. RemoveClassAPI(ClassDTO class)  

Gets a test class and then sets the controller. Adds this class, and then disables a seat within the class. Then attempts to disable the same seat, looking for failure. Finally, the test database is cleaned.  
### public void ReserveSeat()  
**Code Tested**:  
1. MakeClassAPI(ClassDTO class)  
2. ReserveSeatAPI(ClassDTO class)  
3. RemoveClassAPI(ClassDTO class)  

Gets a test class and then sets the controller. Adds this class, and then reserves a seat within the class. Then attempts to reserve the same seat, looking for failure. Finally, the test database is cleaned.  
### public void MakeAndRemoveClass()  
**Code Tested**: 
1. MakeClassAPI(ClassDTO class)  
2. RemoveClassAPI(ClassDTO class)  

Gets a test class and then sets the controller. Adds this class, and then attempts to add the same class looking for failure. Then, removes the class, followed by an attempt to remove the same class, looking for failure. Finally, the test database is cleaned.  
### public void AddClass()  
**Code Tested**: 
1. RemoveStudent(StudentDTO student)  
2. AddStudent(StudentDTO student)  
3. AddClass(ClassDTO class)  

Gets a test student and then sets the controller. Removes any pre-existing students, and then attempts to add the given student. Upon success, attempts to add the given class.     
### private List<StudentDTO> GetTestStudents()  
**Code Tested**: General DTO building  
Creates a general Student DTO to be used in aforementioned test methods  
### private ClassDTO GetTestClass()  
**Code Tested**: General DTO building  
Creates a general Class DTO to be used in aforementioned test methods  