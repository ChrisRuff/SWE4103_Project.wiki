Contained in the namespace 'backend', DatabaseConnectorProf.cs is designed to facilitate professor specific connections and interactions with the mongoDB database, and will accept only one simultaneous connection.  
# Functions:  
### public bool CheckPassProf(string email, string pass)  
**Input**: 
1. string representing the professor email  
2. string representing the professor password  

**Output**: boolean value of true representing success  
Checks the validity of a professor password, returning default value of true  
### public bool AddProf(string name, string email, string pass)  
**Input**:  
1. string representing the professor name  
2. string representing the professor email  
3. string representing the professor password  

**Output**: boolean value indicating true if the professor added successfully, false otherwise  
Creates a filter to find if this is a pre-existing prof and return false if so, otherwise creates a professor document, adding the inputted information and initializing an array of classes, and finally inserting said document into the database appropriately.  
### public bool RemoveProf(string email)  
**Input**: string representing the email of the prof to be removed  
**Output**: boolean value indicating true if the prof successfully removed, false otherwise  
Creates a filter to find if the specified professor exists, and if so deletes, returns false otherwise  
### public bool AddClassProf(string email, string className)  
**Input**:  
1. string representing the email of the professor  
2. string representing the name of the class to be added  

**Output**: boolean value indicating true if the class added successfully, false otherwise  
Creates a filter to find the professor with the given email. Creates an update routine to add a class. Should the filter find a prof, the class is then added and true is returned, false otherwise.  
### public List<String> GetProfClassNames(string email)  
**Input**: string representing the email of the desired professor  
**Output**: a list of strings, contained within is the classes which have been found for the specified professor  
Searches the database for the professor with the given email. Throws an exception upon failure, creates and updates a list with the found class names if a professor is found  
### public ProfDTO GetProf(string email)  
**Input**: string representing the email of the Professor to be retrieved  
**Output**: The ProfDTO corresponding to the inputted email  
Creates a query based on the inputted email string, then attempts to find this query. Should this fail, an exception is thrown. Otherwise, for the first resultant prof from the query, their information (name, email, classes) are retrieved from the query result, converted to the necessary form, then added to a previously initialized empty DTO, which is returned upon completion   