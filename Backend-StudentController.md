Contained within the namespace 'backend', StudentController.cs serves as the API controller for the Student DTO  
# Functions  
### public StudentController(ILogger StudentController logger)  
**Input**: The logger which is to be used throughout the student controlling process  
**Output**: N/A  
Sets up the default logger for the rest of the functionality contained within the program  
### public List StudentDTO AddStudent(List StudentDTO students)  
**Input**: A list of Student DTO's which is to be added to the database  
**Output**: A list which mirrors the input  
Goes through the list of Student DTO's and adds the object at each index to the appropriate area of the database  
### public List StudentDTO RemoveStudent(List StudentDTO students)  
**Input**: A list of Student DTO's which is to be removed  
**Output**: The revised list of Student DTO's  
Cycles through the inputted list, clearing it of the student email at each given index, updating the database appropriately   
### public List StudentDTO RemoveClassFromStudent(List StudentDTO students)  
**Input**: A list of Student DTO's which are to have a class removed  
**Output**: A related list of Student DTO's with updated response field  
Traverses through the inputted list of Student DTO's, and for each student traverses their corresponding list of enrolled classes, updated their response field based on the success of attempted removal via 'RemoveClassFromStudent' from the Database Connector. Finally returns this response updated list of DTO's   
### public StudentDTO GetStudentAPI(StudentDTO student)  
**Input**: A Student DTO  
**Output**: A related significant Student DTO  
Executes a CheckPass on the inputted student, and upon success will retrieve this student and set their response accordingly, then returning said student DTO upon completion  
### public List StudentDTO LoginStudent(List StudentDTO students)  
**Input**: A list of StudentDTO's to be logged into the system  
**Output**: A related list of StudentDTO's with edited response field  
Loops through the inputted list of StudentDTO's, checking the credentials of each using CheckPassStudent from the DatabaseConnector. Edits the response of each object based on the success of this check, and returns the corresponding list  
### public List StudentDTO AddClass(List StudentDTO students)  
**Input**: A list of Student DTO's to have a class added  
**Output**: A related list of StudentDTO's with edited response field  
Loops through the inputted list of StudentDTO's, and loops through the corresponding list of classes contained in each of these students, adding each using AddClass from the DatabaseConnector. Edits the response field of each object based on the success of this functionality   

 
 
