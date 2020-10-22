Contained within the namespace 'backend', DatabaseConnector.cs is built to facilitate connections and interactions with the MongoDB database.  It will only accept one instance of a connection at a time.  
# Functions:  
### private DatabaseConnector()  
**Input**: N/A  
**Output**: N/A  
Creates a new mongo client and connects to the various tables we will need (database, classes, profs, students)  
  
### public void Wipe()  
**Input**: N/A  
**Output**: N/A  
Clears the database of the attendance and resets the student and class documents  
      
### public static DatabaseConector Connector  
**Input**: N/A  
**Output**: N/A  
Checks for an existing active connection to use, otherwise establishes a new one to be used for any corresponding functionality

     
    