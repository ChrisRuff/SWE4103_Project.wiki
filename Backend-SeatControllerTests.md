In the namespace 'test', tests the functionality contained within the SeatController program  
# Functions  
### public void AddAndGetSeat()  
#### Code Tested:  
1. GetSeatAPI(List<StudentDTO> students)  
2. AddSeatAPI(List<StudentDTO> students)  
3. AddStudent(List<StudentDTO> students)  
4. RemoveStudent(List<StudentDTO> students)  
5. AddClass(List<StudentDTO> students)  

Creates a new list of test students, and seat student and class controllers. Attempts to get a seat before any adding, expecting failure. Then adds a student, class, and seat, checking for accuracy. Then ensures that the seat can be retrieved, and finally cleans things up by removing the added data  
### public void DisableSeat()  
#### Code Tested:  
1. MakeClassAPI(List<ClassDTO> classes)  
2. DisableSeatAPI(List<ClassDTO> classes)  
3. RemoveClassAPI(List<ClassDTO> classes)  

Creates a new list of test classes, and seat and class controllers. Adds a class, and then attempts to disable a seat, expecting success. Attempts to disable the seats again, expecting failure. Cleans up by removing the added data  
### public void ReserveSeat()  
#### Code Tested:  
1. MakeClassAPI(List<ClassDTO> classes)  
2. ReserveSeatAPI(List<ClassDTO> classes)  
3. RemoveClassAPI(List<ClassDTO> classes)  

Creates a new list of test classes, and seat and class controllers. Adds a class, and then attempts to reserve a seat, expecting success. Attempts to reserve the seats again, expecting failure. Cleans up by removing the added data    