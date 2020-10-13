Contained within the namespace 'backend', StudentController.cs serves as the API controller for the Student DTO  
# Functions  
### public StudentController(ILogger<StudentController> logger)  
**Input**: The logger which is to be used throughout the student controlling process  
**Output**: N/A  
Sets up the default logger for the rest of the functionality contained within the program  
### public List<StudentDTO> AddStudent(List<StudentDTO> students)  
**Input**: A list of Student DTO's which is to be added to the database  
**Output**: A list which mirrors the input  
Goes through the list of Student DTO's and adds the object at each index to the appropriate area of the database  
### public List<StudentDTO> AddSeatAPI(List<StudentDTO> students)  
**Input**: A list of Student DTO's which is to be added to the database  
**Output**: A list which mirrors the input  
Goes through the list of Student DTO's, cycles through each objects corresponding list of classes, finding the seat location for each and adding these to the appropriate location in the database  
### public StudentDTO GetSeatAPI(StudentDTO student)  
**Input**: A Student DTO representing the student whos seat is desired  
**Output**: An updated Student DTO object  
Retrieves the seat objects contained within the StudentDTO and updates the database appropriately    
