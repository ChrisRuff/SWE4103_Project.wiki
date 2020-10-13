These are the DTO's which have been specified within the namespace 'backend.Controllers.Models', and are used to access and move object information about throughout the various levels of the project  
## ClassDTO   
### public string className  
**get** retrieves the name of the class (string)   
**set** edits the name of the class (string)    
### public SeatDTO seat  
**get** retrieves the seat in the class (SeatDTO)  
**set** edits the seat in the class (SeatDTO)  
## SeatDTO  
### public int x  
**get** retrieves the horizontal component of the seats location (integer)  
**set** edits the horizontal component of the seats location (integer)  
### public int y  
**get** retrieves the vertical component of the seats location (integer)  
**set** edits the vertical component of the seats location (integer)  
## StudentDTO  
### public string studentName  
**get** retrieves the student name (string)  
**set** edits the student name (string)  
### public ClassDTO[] classes  
**get** retrieves the array representing the classes the student currently is associated with (array of ClassDTO's)  
**set** edits the array of classes the student is currently associated with (array of ClassDTO's)  
### public string email  
**get** retrieves the students email (string)  
**set** edits the students email (string)  
### public string pass  
**get** retrieves the students password(string)  
**set** edits the students password (string)  
### public bool response  
**get** retrieves a true or false value  
**set** edits the true or false value  