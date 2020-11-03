Contained within the namespace 'backend', ProfController.cs serves as the API controller for the Professor DTO  
# Functions  
### public ProfController(ILogger logger)
**Input**: The logger which is to be used throughout the professor controlling process  
**Output**: N/A  
Sets up the default logger for the rest of the functionality contained within the program    
### public List<ProfDTO> AddProfAPI(List<ProfDTO> profs)  
**Input**: A list of ProfDTO's which are to be added  
**Output**: A corresponding list of ProfDTO's with edited response field  
Reads in a list of DTO's to be added, and attempts to do so. Edits each objects corresponding response field to indicate the success of each individual addition  
### public List<ProfDTO> RemoveProfAPI(List<ProfDTO> profs)  
**Input**: A list of ProfDTO's which are to be removed  
**Output**: A corresponding list of ProfDTO's with edited response field  
Reads in a list of DTO's to be removed, and attempts to do so. Edits each objects corresponding response field to indicate the success of each individual removal  
### public List<ProfDTO> AddClassAPI(List<ProfDTO> profs)  
**Input**: A list of ProfDTO's which have classes to be added  
**Output**: A corresponding list of ProfDTO's with edited response field  
Reads in a list of DTO's which have classes to be added, and loops through each object, and within this each objects class list, attempting to add each. Edits each objects corresponding response field to indicate the success of the addition of said objects classes  
### public List<String> GetClassesAPI(List<ProfDTO> profs)  
**Input**: A list of ProfDTO's (in this case of length 1) for which the corresponding classes are desired    
**Output**: A list of the classes for the professor specified, represented by name in Strings  
Attempts to retrieve the class names given the ProfDTO using the functionality GetProfClassnames, throwing an exception and returning a blank list upon failure  
### public List<ProfDTO> LoginProf(List<ProfDTO> profs)  
**Input**: A list of ProfDTO's to be logged into the system  
**Output**: A list of ProfDTO's with edited response field  
Reads in a list of ProfDTO's, looping through each object and checking the credentials for each using CheckPassProf from the DatabaseConnector. Edits the response field of each object based on the success of this method call, returning the corresponding list  