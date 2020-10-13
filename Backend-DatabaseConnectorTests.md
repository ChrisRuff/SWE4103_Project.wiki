In the namespace test, testing the functionality of the DatabaseConnector class  
# Functions  
### public void AddRemoveStudents()  
#### Code Tested:  
1. AddStudent()  
2. RemoveStudent()  

Make sure there are no pre-existing students of a given name. A student is added, then removed. Then, attempt to remove the student again, which should result in false due to the student already being removed  
### public void NewClassAndAbsent()  
#### Code Tested:  
1. RemoveStudent()  
2. AddStudent()  
3. AddClass()  
4. IsAbsent()  

Make sure there are no pre-existing students of a given name. A student is added, and a class is added. Absence is then tested for, and then the student is removed to clear way for further tests  
#### public void AddSeatAndRead()  
#### Code Tested:  
1. RemoveStudent()  
2. AddStudent()  
3. AddSeat()  
4. GetSeat()  

Make sure there are no pre-existing students of a given name, then add this student, then attempt to add this student again with a desired output of false, as the student has already been added. See what happens when attempt to retrieve a students seat that doesn't exist, then add a seat for this student and ensure this worked. Then change this seat assignment for the student, and assert that this worked. Finally, check to see that an exception is thrown when a seat is searched for in a class for which a student is not assigned 