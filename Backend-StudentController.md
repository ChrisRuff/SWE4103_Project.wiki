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
### public List<StudentDTO> RemoveStudent(List<StudentDTO> students)  
**Input**: A list of Student DTO's which is to be removed  
**Output**: The revised list of Student DTO's  
Cycles through the inputted list, clearing it of the student email at each given index, updating the database appropriately  
### public List<StudentDTO> AddClass(List<StudentDTO> students)  
**Input**: A list of significant Student DTO's  
**Output**: A revised version of the inputted list  
Cycles through the inputted list, adding class objects to the corresponding indexes in the inputted list, and updating the data accordingly  
### public StudentDTO GetStudentAPI(StudentDTO student)  
**Input**: A Student DTO  
**Output**: A related significant Student DTO  
Executes a CheckPass on the inputted student, and upon success will retrieve this student and set their response accordingly, then returning said student DTO upon completion  
### public ClassDTO MakeClassAPI(ClassDTO classDTO)  
**Input**: A Class DTO  
**Output**: A related significant Class DTO  
Through the database connector, attempts to make a new class API in the database where appropriate, updating the response given the outcome of this attempt  
### public ClassDTO DisableSeatAPI(ClassDTO classDTO)  
**Input**: A Class DTO  
**Output**: A related, updated Class DTO  
Through the database connector, attempts to disable a seat in a class within the database where appropriate, updating the response given the outcome of this  
### public ClassDTO ReserveSeatAPI(ClassDTO classDTO)  
**Input**: A Class DTO  
**Output**: A related, updated Class DTO  
Through the database connector, attempts to reserve a seat in the corresponding class within the database where appropriate, updating the response given the outcome of this  
### public ClassDTO RemoveClassAPI(ClassDTO classDTO)  
**Input**: A Class DTO  
**Output**: A related, updated Class DTO  
Through the database connector, attempts to remove a Class API from the database where appropriate, updating the response given the outcome of this  
 
