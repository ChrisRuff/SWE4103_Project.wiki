Contained within the namespace 'backend', SeatController.cs serves as the API controller for the Seat DTO  
# Functions  
### public SeatController(ILogger SeatController logger)  
**Input**: The logger which is to be used throughout the seat controlling process  
**Output**: N/A  
Sets up the default logger for the rest of the functionality contained within the program    
### public List StudentDTO AddSeatAPI(List StudentDTO students)  
**Input**: A list of StudentDTO's which are to have their seats added  
**Output**: A corresponding list of Student DTO's with updated response field  
Reads in a list of DTO's to have their seats added. Ensures each student object has a correct password field, and upon this success immediately attempts to add all seat objects contained within each class for each student. Edits the response field for each Student object to indicate the success of each corresponding seat addition, or sooner should the password check fail  
### public List StudentDTO GetSeatAPI(List StudentDTO students)  
**Input**: A list of Student DTO's which are to have their seats retrieved  
**Output**: A corresponding list of Student DTO's with updated response field  
Reads in a list of DTO's to have their seats retrieved. Ensures each student has a correct password field, and upon this success, filters through all of the students classes, using the getSeat() functionality to retrieve the seat information. Edits the response field for each Student object to indicate the success of each corresponding retrieval, or sooner should the password check fail  
### public List ClassDTO DisableSeatAPI(List ClassDTO classDTOs)  
**Input**: A list of ClassDTO's which are to have seats disabled  
**Output**: A corresponding list of ClassDTO's with updated response field  
Reads in a list of DTO's to have seats disabled. Filters through each and attempts to disable seats using 'DisableSeat' in the DatabaseConnetor, editing the response field to indicate the success of each individual disable  
### public List ClassDTO ReserveSeatAPI(List ClassDTO classDTOs)  
**Input**: A list of ClassDTO's which are to have seats reserved  
**Output**: A corresponding list of ClasssDTO's with updated response field  
Reads in a list of DTO's to have seats reserved. Filters through each and attempts to reserve seats using 'ReserveSeat' in the DatabaseConnetor, editing the response field to indicate the success of each individual reservation  
### public List ClassDTO UnReserveSeatAPI(List ClassDTO classDTOs)  
**Input**: A list of ClassDTO's to have seats unreserved  
**Output**: A corresponding list of ClassDTO's with updated response field  
Traverses the list of inputted ClassDTO's, attempting to unreserve seats within each using 'UnReserveSeat' from the DatabaseConnector, editing the response field based on the success of each attempt, so the final response value within the ClassDTO reflects the overall success of these unreserve attempts  
### public List ClassDTO AccessibleSeatAPI(List ClassDTO classDTOs)  
**Input**: A list of ClassDTO's which are to have seats marked as accessible  
**Output**: A corresponding list of ClassDTO's with updated response field  
Reads in a list of DTO's to have seats marked as accessible. Filters through each and attempts to mark seats as accessible using 'AccessibleSeat' in the DatabaseConnetor, editing the response field to indicate the success of each individual marking  
### public List ClassDTO OpenSeatAPI(List ClassDTO classDTOs)  
**Input**: A list of ClassDTO's which are to have seats marked as open  
**Output**: A corresponding list of ClassDTO's with updated response field  
Reads in a list of DTO's to have seats marked as accessible. Filters through each and attempts to mark seats as open using 'OpenSeat' in the Database Connector, editing the response field to indicate the success of each individual marking   
### public List ClassDTO WipeSeats(List ClassDTO classDTOs)  
**Input**: A list of ClassDTO's which are to be wiped of their seats  
**Output**: A corresponding list of ClassDTO's with updated response field  
Reads in a list of DTO's to have their seats wiped. Filters through each and attempts to wipe using 'WipeSeats' in the DatabaseConnector, editing the response field to indicate the success of each individual wiping  

