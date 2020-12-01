Contained within the namespace 'backend', ClassController.cs serves as the API controller for the Class DTO  
# Functions  
### public ClassController(ILogger ClassController logger)  
**Input**: The logger which is to be used throughout the seat controlling process  
**Output**: N/A  
Sets up the default logger for the rest of the functionality contained within the program  
### public List ClassDTO GetClass(List ClassDTO classes)  
**Input**: A list of ClassDTO's to be retrieved  
**Output**: A corresponding list of ClassDTO's with edited response field  
Reads in a list of DTO's to be retrieved, and traverses through the classes inputted and attempts to retrieve each using 'GetClass' from the DatabseConnector, and updates the response field to indicate the success of each individual retrieval  
### public List<String> GetAllClassesAPI()  
**Input**: N/A  
**Output**: A list of strings representing the classes defined for a given object  
Retrieves and returns a list of strings which represent all classes through the DatabaseConnector GetAllClasses() method  
### public List ClassDTO MakeClassAPI(List ClassDTO classDTOs)  
**Input**: A list of ClassDTO's to be added  
**Output**: A corresponding list of ClassDTO's with edited response field  
Reads in a list of DTO's to be added (made). Traverses through each class inputted and attempts to create each using 'MakeClass' from the DatabaseConnector, and updates the response field to indicate the success of each individual creation  
### public List ClassDTO RemoveClassAPI(List ClassDTO classDTOs)  
**Input**: A list of ClassDTO's to be removed  
**Output**: A corresponding list of ClassDTO's with edited response field  
Reads in a list of DTO's to be removed. Traverses through each inputted class and attempts to remove using 'RemoveClass' from the DatabaseConnector, and updates the response field to indicate the success of each unique removal  
### public List ClassDTO ChangeFreqAPI(List ClassDTO classes)  
**Input**: A list of ClassDTO's which are to have their frequency of notification changed  
**Output**: A corresponding list of ClassDTO's with edited response field  
Reads in a list of DTO's to be edited. Traverses through each inputted class and attempts to edit the frequency of each using 'ChangeFreq' from the DatabaseConnector, and updates the response field to indicate the success of each individual edit attempt  
### public List ClassDTO SetMandatoryStatus(List ClassDTO classes)  
**Input**: A list of ClassDTO's to have mandatory status set  
**Output**: A related list of ClassDTO's with edited response field  
Reads in a list of DTO's, traversing through each and setting the mandatory status using 'setMandatory' from the DatabaseConnector, editing the corresponding response field based on the success of this operation   
### public List ClassDTO EditClassAPI(List ClassDTO classes)  
**Input**: A list of ClassDTO's to be edited  
**Output**: A related list of ClassDTO's with edited response field  
Reads in a list of DTO's, traversing through each and editing any desired elements of a class such as name, height, or width using 'EditClass' from the DatabaseConnector, returning the list with corresponding edits made  
### public List StudentRosterDTO AddAttendanceRoster(List StudentRosterDTO rosterDTO)  
**Input**: A list of StudentRosterDTO's to have an attendance roster added  
**Output**: A related list of StudentRosterDTO's with edited response field  
Reads in a list of DTO's, traversing through each and adding an attendance roster for each using 'AddAttendance' from the DatabaseConnector, updating the response field based on the success of each individual addition, and returning the newly updated list  

