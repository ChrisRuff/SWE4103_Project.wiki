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
### public void MakeClassAndDisable()  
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
### public void RemoveClass()  
#### Code Tested:  
1. MakeClass(string name, int x, int y)  
2. AddProf(string name, string email, string pass)  
3. AddClassProf(string email, string name)  
4. GetProfClassNames(string email)  
5. RemoveClass(string name)  

Makes a class to be used for testing. Creates a prof and adds the class to this prof. Assures that the first class Object found in this prof object is the appropriate one we have added. Now attempts to remove the class that was previously added. Tries to retrieve a count of class objects from the prof, expecting a return of 0. 
### public void setMandatory()  
#### Code Tested:  
1. RemoveClass(string name)  
2. setMandatory(string name, bool mandatory)  
3. MakeClass(string name, int x, int y)  
4. GetClass(string name)  

Initializes test data by removing a desired class, ensuring there is no mandatory setting for a class that doesn't exist, and then creating a class to be used for tests. This class has its mandatory status retrieved, expecting false to begin. The status is then attempted to be set to true, with this being asserted to true. This same set of operations is done with the mandatory setting being edited to show as false, with this being asserted as True for the expected outcome of a mandatory setting as false. The class is then removed to clean up  
### public void ProfLogin()  
#### Code Tested:  
1. AddProf(string name, string email, string pass)  
2. RemoveProf(string email)  
3. CheckPassProf(string email, string pass)  

Add a professor with specified credentials, then remove a professor with different credentials. Login for the first prof added with proper inputs, expecting success. Then, try with the wrong credential input, expecting failure. Now, tries to login with the credentials for the professor that was removed earlier, expecting failure  
### public void StudentLogin()  
#### Code Tested:  
1. AddStudent(string name, string email, string pass)  
2. RemoveStudent(string email)  
3. CheckPassStudent(string email, string pass)  

Add a student with specified credentials, then remove a student with different credentials. Login for the first student added with proper inputs, expecting success. Then, try with the wrong credential input, expecting failure. Now, tries to login with the credentials for the student that was removed earlier, expecting failure  
### public void GetStudent()  
#### Code Tested:  
1. AddStudent(string name, string email, string pass)  
2. AddClass(string email, string name)  
3. AddSeat(string email, string name, int x, int y)  
4. GetStudent(string email)  
5. RemoveStudent(string email)  

Ensure a given student doesn't exist. Now create a student, add two classes to this created student and a seat within each class within the student. Retrieve the student and set this retrieved student equal to a variable for testing. Check that all credentials for this student match the ones manually assigned upon creation (name, email, classes and corresponding seat co-ordinates). Finally remove the student that was created to clean up.  
### public void AddAttendance()  
#### Code Tested:  
1. MakeClass(string name, int x, int y)  
2. AddAttendance(string name, string date, string[] students)  
3. RemoveClass(string name)  

Ensure a class of a given name doesn't exist, then create this class. Create a string array of student names for testing, then use this array to add attendance to this created class. Add another attendance using the same data but a different date. Create a new and different student name test string array, and add attendance again. Store all the results of these additions in separate variables, and assert all being true indicating successful completion of attendance adding  
### public void EditSeatPlan()  
#### Code Tested:  
1. MakeClass(string name, int x, int y)  
2. GetClass(string name)  
3. EditClass(string name, int x, int y)  
4. RemoveClass(string name)  

Ensure a class of a given name doesn't exist, then create this class. Set a variable equal to the result of the attempted retrieval of this class. Assert that the dimensions of this variable representing the class is in fact the same as what was specified upon creation. Now edit the class, asserting that this action is successful. Now re-assign the variable to the retrieval of the edited class, and assert that these dimensions are what was specified upon editing the class  
### public void UnReserveSeat()  
#### Code Tested:  
1. MakeClass(string name, int x, int y)  
2. AddStudent(string name, string email, string pass)  
3. ReserveSeat(string name, int x, int y, string email)  
4. UnReserveSeat(string name, int x, int y)  

Ensure a class of a given name doesn't exist, then create this class. Assert this action being executed successfully, then assert failure upon trying to make the class again. Add a student to the database, then assert success when reserving a seat for this student in the created class. Assert success upon un-reserving this same seat, and assert failure upon attempting to once again unreserve the seat which has been previously unreserved  