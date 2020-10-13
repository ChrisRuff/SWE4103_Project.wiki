In the namespace 'test', tests the functionality contained within the StudentController program  
# Functions  
### public void AddStudent()  
**Code Tested**:  
1. RemoveStudent()  
2. AddStudent()  

Gets a group of test students and sets the controller. Removes pre-existing students and attempts to add the previously indicated test students.  
### public void GetSeat()  
**Code Tested**: GetSeatAPI(StudentDTO student)  
Gets a test student and sets the controller. Calls the GetSeatAPI on this student.  
### private List<StudentDTO> GetTestStudents()  
**Code Tested**: General DTO building  
Creates a list of general student DTO's to be used in aforementioned test methods  
### private StudentDTO GetTestStudent()  
**Code Tested**: General DTO building  
Creates a test seat to be placed in a test class, all to be placed inside a new general Student DTO to be used for testing in aforementioned test methods