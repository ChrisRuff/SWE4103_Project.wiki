Contained within the namespace 'backend', DatabaseConnector.cs is built to facilitate connections and interactions with the MongoDB database.  It will only accept one instance of a connection at a time.  
# Functions:  
### private DatabaseConnector()  
**Input**: N/A  
**Output**: N/A  
Creates a new mongo client and connects to the various tables we will need (database, classes, profs, students)  
### public bool AddStudent(string name, string[] classNames, string email)  
**Input**:
1. string representing student name
2. string array representing class names
3. string representing student email  

**Output**:  boolean value indicating true if student added properly, false otherwise  
Creates a filter which will find a student matching the given email, creates an array of classes the student has, creates the corresponding student document and inserts into the database.  
### public bool RemoveStudent(string email)  
**Input**:
1. string representing the email of the student who is to be removed  

**Output**:  boolean value indicating true if student successfully removed, false otherwise  
Creates a filter which will find the student with the given email, and delete said student if the search query produces a result  
### public bool AddClass(string studentEmail, string className)  
**Input**: 
1. string representing the email of the desired student
2. string representing the name of the class to be added  

**Output**: boolean value indicating true if the class added successfully, false otherwise  
Creates a filter to find the student with the given email, creates a new update protocol which make a new class doc and updates the existing definition by adding said class doc, and executes this process if the query yields a result  
### public bool AddSeat(string studentEmail, string className, int x, int y)  
**Input**:
1. string representing the email of the student
2. string representing the name of the desired class
3. integer value representing the horizontal orientation of the desired seat
4. integer value representing the vertical value of the desired seat  

**Output**: Boolean value indicating true if the seat added successfully, false otherwise  
Creates a filter that finds the student and the correct corresponding class, creates a new seat using the given x and y orientation values, and updates the database with said seat if the query yields a result  
### public int[] GetSeat(string studentEmail, string className)  
**Input**:
1. string representing the email for a given student  
2. string representing the desired class name  

**Output**: An integer array containing the x and y values representing the orientation of a given seat  
Creates a filter that searches for the right student, and searches for the right class upon finding said student.  If this class is found, the corresponding seat is returned, otherwise an exception is thrown  
### public bool IsAbsent(string studentEmail, string className)
**Input**:  
1. string representing the desired students email  
2. string representing the name of the specified class  

**Output**: boolean value indicating true if the student is found absent, false otherwise  
Creates a filter that finds the correct student, and then the correct class using said students class array.  The value from this query is then implemented by one.  Should this query result in success, the students attendance status is updated   
### public StudentDTO GetStudent(string email)  
**Input**: string representing the email for the desired student  
**Output**: a data object representing the specified student  
Creates a filter which finds the student with the corresponding email, builds this students DTO by retrieving the students personal, class and seat information  
### public void Wipe()  
**Input**: N/A  
**Output**: N/A  
Clears the database of the attendance and resets the student and class documents  
### public bool MakeClass(string name, int width, int height)  
**Input**:  
1. string representing the name of the class which is to be added  
2. integer value representing the amount of columns of seats in the class  
3. integer value representing the amount of rows of seats in the class  

**Output**: boolean value indicating true if the class is successfully added, false otherwise  
Creates a filter which searches for pre-existing classes of the same name. If no such thing found, creates a new class document using the given information and adds to the database  
### public bool DisableSeat(string className, int x, int y)  
**Input**:  
1. string representing the class for which the seat is to be disabled  
2. integer value representing the horizontal orientation of the seat  
3. integer value representing the vertical orientation of the seat  

**Output**: boolean value indicating true if the seat successfully removed, false otherwise  
Creates a filter to find if the class with the given name exists. If so, ensures the given dimensions do not exceed those specified for the class. If they do not, updates the class document within the database  
### public bool ReserveSeat(string className, int x, int y)  
**Input**:  
1. string representing the class for which the seat is to be reserved  
2. integer value representing the horizontal orientation of the seat  
3. integer value representing the vertical orientation of the seat  

**Output**: boolean value indicating true if the seat is reserved successfully, false otherwise  
Creates a filter to find if the class with the given name exists. If so, ensures the given dimensions do not exceed those specified for the class. If they do not, updates the class document within the database  
### public bool RemoveClass(string className)  
**Input**: string representing the name of the class to be removed  
**Output**: boolean value indicating true if the class successfully removed, false otherwise  
Creates a filter which will find if the class with this name actually exists, and if so does the work of actually removing it from the database  
### public static DatabaseConnector Connector  
**Input**: N/A  
**Output**: N/A  
Creates a new connection if it does not detect a pre-existing one       


     
    