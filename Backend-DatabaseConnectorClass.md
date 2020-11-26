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
Creates a filter which will find the class based on the given name, create a related DTO to be returned, and retrieve the significant disabled and reserved seats for this object  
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