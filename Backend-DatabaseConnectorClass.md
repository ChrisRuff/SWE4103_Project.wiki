Contained within the namespace 'backend', DatabaseConnectorClass.cs is designed to facilitate class specific connections and interactions with the mongoDB database. It will accept only one connection at a time.  
# Functions:  
### public bool MakeClass(string name, int width, int height)  
**Input**:  
1. string representing the name of the class which is to be added  
2. integer value representing the amount of columns of seats in the class  
3. integer value representing the amount of rows of seats in the class  

**Output**: boolean value indicating true if the class is successfully added, false otherwise  
Creates a filter which searches for pre-existing classes of the same name. If no such thing found, creates a new class document using the given information and adds to the database  
### public bool DisableSeat(string className, int x, int y)  
**Input**:  
1. string representing the class for which the seat is to be disabled  
2. integer value representing the horizontal orientation of the seat  
3. integer value representing the vertical orientation of the seat  

**Output**: boolean value indicating true if the seat successfully removed, false otherwise  
Creates a filter to find if the class with the given name exists. If so, ensures the given dimensions do not exceed those specified for the class. If they do not, updates the class document within the database  
### public bool OpenSeat(string className, int x, int y)  
**Input**:  
1. string representing the class name  
2. integer value representing the horizontal orientation of the seat  
3. integer value representing the vertical orientation of the seat  

**Output**: boolean value indicating true if the seat successfully set as open, false otherwise  
Creates a filter to find the class of a given name. Checks to ensure the class exists and the inputted seat dimensions do not exceed those set for the given class. Should either of these fail, false is returned. Then confirms the seat is not already open, returning false if it is. Otherwise, creates an update routine to update the class document within the database and returning true  
### public bool ReserveSeat(string className, int x, int y)  
**Input**:  
1. string representing the class for which the seat is to be reserved  
2. integer value representing the horizontal orientation of the seat  
3. integer value representing the vertical orientation of the seat  

**Output**: boolean value indicating true if the seat is reserved successfully, false otherwise  
Creates a filter to find if the class with the given name exists. If so, ensures the given dimensions do not exceed those specified for the class. If they do not, updates the class document within the database  
### public List String GetAllClasses()  
**Input**: N/A  
**Output**: A list of strings representing the classes unique to a specified object  
Creates an initially empty string list, then retrieves a query of class objects contained within the object from which this is being called. Traverses through this list and adds the name field for each class object to the aforementioned string list. Upon completion of traversal, returns this list of class names  
### public bool AccessibleSeat(string className, int x, int y)  
**Input**:  
1. string representing the name of the class for which the seat is to be marked absent  
2. integer value representing the horizontal orientation of the seat  
3. integer value representing the vertical orientation of the seat  

**Output**: boolean value indicating true if the seat is marked accessible successfully, false otherwise  
Creates a filter to find if the class with the given name exists. If so, ensures the given dimensions do not exceed those specified for the class. If they do not, updates the class document within the database to reflect the accessible seat in the given location   
### public bool RemoveClass(string className)  
**Input**: string representing the name of the class to be removed  
**Output**: boolean value indicating true if the class removed successfully, false otherwise  
Creates a filter to find if the class with the given name exists. If so, actually deletes this class via updating the class query in both student and professor objects tied to this class by inputting the given class name as the object to be pulled. Finally returns true after all this completed, or false at any point through the process should a search query come back unsatisfactory  
### public bool RemoveClass(string className)  
**Input**: string representing the name of the class to be removed  
**Output**: boolean value indicating true if the class successfully removed, false otherwise  
Creates a filter which will find if the class with this name actually exists, and if so does the work of actually removing it from the database  
### public bool setMandatory(string className, bool mandatory)  
**Input**:  
1. string representing the name of the class  
2. boolean value representing the desired state of mandatory status  

**Output**: boolean value indicating true if the mandatory status successfully changed, false otherwise  
Creates a filter to find the class of a given name, and an update routine to edit the classes mandatory status. Ensures the class exists, returning false if not and executing the aforementioned update routine using the inputted mandatory status value  
### public ClassDTO GetClass(string className)  
**Input**: string representing the name of the class  
**Output**: the ClassDTO corresponding to the inputted class name  
Creates a filter which will find the class based on the given name, create a related DTO to be returned, and retrieve the significant disabled, open, accessible and reserved seats for this object as well as retrieves the roster for this class    
### public bool WipeSeats(string name)  
**Input**: string representing the name of the desired class  
**Output**: boolean value indicating true if the class wiped successfully, false otherwise  
Creates a filter to find the class based on the given name, and upon success resets the seats within the database for the given class to empty arrays  
### public bool ChangeFreq(string className, int newF)  
**Input**:  
1. string representing the name of the class for which the frequency is to be changed  
2. integer representing the new frequency which is to override the previously defined frequency  

**Output**: boolean value indicating true if the frequency changed successfully, false otherwise  
Creates a filter to find the class based on the given name, and upon success creates an update routine which will take the class object found from the filtering and update the frequency with the inputted integer. Returns true upon successful completion of this, or false if some operation fails previous to this point  
### public bool AddAttendance(string className, string date, string[] students)  
**Input**:  
1. string representing the name of the desired class  
2. string representing the day of attendance  
3. string[] representing the students to be marked as absent    

**Output**: boolean value indicating true if the attendance added successfully, false otherwise  
Creates a filter to find classes based on the inputted name and upon success isolates the roster for this class. Should the class not currently have a roster, then traverses the list of students in the inputted array, creating a BsonDocument for each student who is being marked as absent and adding to this newly created roster with the inputted date as an initial absence. If the class already has a roster, the list of inputted students is traversed, and within each index of this traversal the class roster is traversed, the specified student is tested against the current roster object for equality, and upon equality this student within the roster has the date added as an absence. Once this absence is added, the index within the student array is marked as 'included'. These traversals deal with the students who have previously missed a class. To deal with the students having their first absence, the list of students is again traversed, and for any index not marked as 'included', a BsonDocument is created with an initial absence on the inputted day and added to the roster. Should any of the searching queries resultant output be empty, false is returned, otherwise true is returned upon the completion of all student updating  
### public bool EditClass(string className, int width, int height)  
**Input**:  
1. string representing the class name  
2. integer value representing the horizontal orientation of the class  
3. integer value representing the vertical orientation of the class  

**Output**: boolean value indicating true if the class edited successfully, false otherwise  
Creates a filter to find a class based on the inputted name, returning false if no class found. Next creates an update routine which updates the width and height of the discovered class. Finally returns the boolean value retrieved from applying 'WipeSeats' to the class that was found, which is done in order to re-initialize the seat grid for the class    