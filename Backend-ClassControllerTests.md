In the namespace test, testing the functionality of the ClassController class  
# Functions  
### public void MakeAndRemoveClass()  
#### Code Tested:  
1. RemoveClassAPI(List<ClassDTO> classes)  
2. AddClassAPI(List<ClassDTO> classes)  

Creates test classes and a controller. Adds the class, and then attempts to add the class again expecting failure. Deletes the class, and then attempts to delete the class again, expecting failure  
### public void AddClass()  
#### Code Tested:  
1. RemoveStudent(string email)  
2. AddStudent(List<StudentDTO> students)  
3. AddClass(List<StudentDTO> students)  

Creates test students, as well as student and class controllers. Removes any pre-existing students that would interfere. Attempts to add a student, and upon success adds a class to this student, monitoring success indicating output. Finally, cleans up by removing additions