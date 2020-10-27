Contained within the namespace 'backend', ClassController.cs serves as the API controller for the Class DTO  
# Functions  
### public ClassController(ILogger<ClassController> logger)  
**Input**: The logger which is to be used throughout the seat controlling process  
**Output**: N/A  
Sets up the default logger for the rest of the functionality contained within the program  
### public List<ClassDTO> GetClass(List<ClassDTO> classes)  
**Input**: A list of ClassDTO's to be retrieved  
**Output**: A corresponding list of ClassDTO's with edited response field  
Reads in a list of DTO's to be retrieved, and traverses through the classes inputted and attempts to retrieve each using 'GetClass' from the DatabseConnector, and updates the response field to indicate the success of each individual retrieval  
### public List<ClassDTO> MakeClassAPI(List<ClassDTO> classDTOs)  
**Input**: A list of ClassDTO's to be added  
**Output**: A corresponding list of ClassDTO's with edited response field  
Reads in a list of DTO's to be added (made). Traverses through each class inputted and attempts to create each using 'MakeClass' from the DatabaseConnector, and updates the response field to indicate the success of each individual creation  
### public List<ClassDTO> RemoveClassAPI(List<ClassDTO> classDTOs)  
**Input**: A list of ClassDTO's to be removed  
**Output**: A corresponding list of ClassDTO's with edited response field  
Reads in a list of DTO's to be removed. Traverses through each inputted class and attempts to remove using 'RemoveClass' from the DatabaseConnector, and updates the response field to indicate the success of each unique removal  
### public List<StudentDTO> AddClass(List<StudentDTO> students)  
**Input**: A list of StudentDTO's to have classes added within  
**Output**: A corresponding list of StudentDTO's with edited response field  
Reads in a list of DTO's to have classes added within. Traverses through each inputted student, and then each class within this student. Attempts to add these classes using 'AddClass' from the DatabaseConnector, and updates the response field to indicate the success of each individual addition 

