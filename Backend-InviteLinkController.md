Contained within the namespace 'backend', InviteLinkController.cs serves as a controller to handle functionality related to the class link generation functionality  
# Functions  
### public InviteLinkController(ILogger InviteLinkController logger)  
**Input**: The logger which is to be used throughout the invitation link controlling process  
**Output**: N/A  
Sets up the default logger for the rest of the functionality contained within the program  
### public List ClassDTO GenerateClassCodeAPI(List ClassDTO classDTOs)  
**Input**: A list of ClassDTO's which are to have invitation codes generated  
**Output**: A related list of ClassDTO's with updated response field  
Traverses through the inputted list of Class objects, generating an invitation link for each individual object using 'GenerateInvitieKey' from the DatabaseConnector. Updates the response field of each case based on the success of each corresponding generation  
### public List ClassDTO GetClassCodeAPI(List ClassDTO classDTOs)  
**Input**: A list of ClassDTO's to have their invite link codes retirieved  
**Output**: A related list of ClassDTO's with updated response field  
Traverses through the inputted list of Class objects, and for each individual case retrieves the invitation code using 'GetInviteKey' from the DatabaseConnector. Updates the response field of each object based on the success of each corresponding retrieval