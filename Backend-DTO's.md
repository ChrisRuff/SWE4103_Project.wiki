These are the DTO's which have been specified within the namespace 'backend.Controllers.Models', and are used to access and move object information about throughout the various levels of the project  
## ClassDTO   
### public string className  
**get** retrieves the name of the class (string)   
**set** edits the name of the class (string)    
### public SeatDTO seat  
**get** retrieves the seat in the class (SeatDTO)  
**set** edits the seat in the class (SeatDTO)  
### public int width  
**get** retrieves the horizontal spec of the class (int)   
**set** edits the horizontal spec of the class (int)  
### public int height  
**get** retrieves the vertical spec of the class (int)   
**set** edits the vertical spec of the class (int)  
### public int notificationFreq  
**get** retrieves the value representing the desired frequency of notification for a class (int)  
**set** edits the value representing the desired frequency of notification for a class (int)  
### public SeatDTO[] DisabledSeats  
**get** retrieves the array of disabled seats of the class (SeatDTO[])   
**set** edits the array of disabled seats of the class (SeatDTO[])  
### public SeatDTO[] ReservedSeats  
**get** retrieves the array of reserved seats of the class (SeatDTO[])   
**set** edits the array of reserved seats of the class (SeatDTO[])  
### public SeatDTO[] AccessibleSeats  
**get** retrieves the array of seats marked as accessible in the class (SeatDTO[])  
**set** edits the array of seats marked as accessible in the class (SeatDTO[])  
### public bool response  
**get** retrieves the response value of some functionality of the class (bool)   
**set** edits the response value of some functionality of the class (bool)   
## SeatDTO  
### public int x  
**get** retrieves the horizontal component of the seats location (integer)  
**set** edits the horizontal component of the seats location (integer)  
### public int y  
**get** retrieves the vertical component of the seats location (integer)  
**set** edits the vertical component of the seats location (integer)  
## ProfDTO  
### public string name  
**get** retrieves the professor name (string)  
**set** edits the professor name (string)  
### public string email  
**get** retrieves the email of the professor (string)  
**set** edits the email of the professor (string)  
### public string pass  
**get** retrieves the professor password (string)  
**set** edits the professor password (string)  
### public ClassDTO[] classes  
**get** retrieves the array of classes for a professor (ClassDTO[])  
**set** edits the array of classes for a professor (ClassDTO[])  
### public bool response  
**get** retrieves a true or false value  
**set** edits a true or false value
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