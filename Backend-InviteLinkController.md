Contained within the namespace 'backend', InviteLinkController.cs serves as the API controller for the invite link functionality  
# Functions  
### public string GenerateInviteKey(string className)  
**Input**: string representing the name of the class  
**Output**: string representing the link generated to register for this given class  
Creates a filter to find the class with the specified name, ensuring its accuracy and throwing an exception otherwise. Then creates an alphanumeric language key and using this generates a random string of length 8. Creates a class document based on the inputted class name and this generated key link which is then inserted into the database  
### public string GetInviteKey(string classCode)  
**Input**: string representing the code unique to a particular class  
**Output**: string representing the name of the class represented by this code  
Creates a filter to find a class based on the inputted code. If none found an exception is thrown, otherwise the name of the class that is found from this code is returned  
 