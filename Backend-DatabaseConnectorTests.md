In the namespace test, testing the functionality of the DatabaseConnector class  
# Functions  
### public void AddRemoveStudents()  
#### Code Tested:  
1. AddStudent(string name, string email, string pass)  
2. RemoveStudent(string email)  

Make sure there are no pre-existing students of a given name. A student is added, then removed. Then, attempt to remove the student again, which should result in false due to the student already being removed  
### public void AddRemoveProfs()  
#### Code Tested:  
1. RemoveProf(string email)  
2. AddProf(string name, string email, string pass)  

Make sure there are no pre-existing professors of a given name, then add a professor. Remove this prof, then attempt to remove them again, expecting failure.  
### public void NewClassAndAbsent()  
#### Code Tested:  
1. RemoveStudent(string email)  
2. AddStudent(string name, string email, string pass)  
3. AddClass(string email, string name)  
4. IsAbsent(string email, string name)  

Make sure there are no pre-existing students of a given name. A student is added, and a class is added. Absence is then tested for, and then the student is removed to clear way for further tests  
### public void AddSeatAndRead()  
#### Code Tested:  
1. RemoveStudent(string email)  
2. AddStudent(string name, string email, string pass)  
3. AddSeat(string email, string name, int x, int y)  
4. GetSeat(string email, string name)  

Make sure there are no pre-existing students of a given name, then add this student, then attempt to add this student again with a desired output of false, as the student has already been added. See what happens when attempt to retrieve a students seat that doesn't exist, then add a seat for this student and ensure this worked. Then change this seat assignment for the student, and assert that this worked. Finally, check to see that an exception is thrown when a seat is searched for in a class for which a student is not assigned  
### public void GetStudent()  
#### Code Tested:  
1. AddStudent(string name, string email, string pass)  
2. AddClass(string email, string name)  
3. AddSeat(string email, string name, int x, int y)  
4. GetStudent(string email)  
5. RemoveStudent(string email)  

Makes sure there are no students existing of a given name, then add a student of this name, further adding classes to this student, and seats to these classes. Then attempts to retrieve this student, and tests to see that when getting all the information previously allocated, it results in successful expected results. Finally, removes this student  
### public void MakeClassAndReserve()  
#### Code Tested: 
1. MakeClass(string name, int x, int y)  
2. RemoveClass(string name)  
3. ReserveSeat(string name, int x, int y)  

Makes sure there are no classes existing of a given name, makes a class of this name, then attempts to make again, expecting failure. Reserves a seat of a given orientation from this class, then attempts to reserve the same seat again, expecting failure. 
### public void MakeClassAndDisableSeat()  
#### Code Tested: 
1. MakeClass(string name, int x, int y)  
2. RemoveClass(string name)  
3. DisableSeat(string name, int x, int y)  

Makes sure there are no classes existing of a given name, makes a class of this name, then attempts to make again, expecting failure. Disables a seat of a given orientation from this class, then attempts to disable the same seat again, expecting failure.  
### public void MakeClassAndAccessible()  
#### Code Tested:  
1. MakeClass(string name, int x, int y)  
2. RemoveClass(string name)  
3. AccessibleSeat(string name, int x, int y)  

Make sure there are no classes existing of a given name, make a class of this name, then attempts to make again, expecting failure. Makes accessible a seat of a given orientation from this class, then attempts to make the same seat accessible again, expecting failure. Attempts to make accessible a seat of out of bounds orientation, as well as of a non-existing class, expecting failure for both. Finally, removes the class.  
### public void GetProfsClasses()  
#### Code Tested:  
1. AddProf(string name, string email, string pass)  
2. AddClassProf(string email, string name)  
3. GetProfClassName(string email)  
4. RemoveProf(string email)  

Ensures there are no pre-existing profs of a given name, then adds this prof. Adds classes to this prof. Gets the list of these class names, and checks to see that they match what is expected. Attempts to retrieve the list of class names for an uninitialized prof, expecting failure.  
### public void GetClassTest()  
#### Code Tested:  
1. MakeClass(string name, int x, int y)  
2. DisableSeat(string name, int x, int y)  
3. ReserveSeat(string name, int x, int y)  
4. GetClass(string name)  
5. RemoveClass(string name)  

Ensures there are no pre-existing classes of a given name, and then adds this class. Disables and reserves multiple seats for this class. Retrieves the ClassDTO that has been created, and checks to ensure that all the data stored thus far has transferred and is represented properly. Removes this class, then attempts to retrieve the DTO again, expecting an exception/failure.  