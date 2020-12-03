Contained within the namespace 'backend', DatabaseConnectorStudent.cs is designed to facilitate any student concerned connections and interactions with the mongoDB database. It will only accept one instance of a connection at a time.  
# Functions:  
### public bool CheckPassStudent(string email, string pass)  
**Input**:  
1. string representing student email  
2. string representing the student password  

**Output**: boolean value of default true  
Simply returns true, to be used as an indication of success  
### public bool AddStudent(string name, string email, string pass)  
**Input**:
1. string representing student name
2. string representing student email  
3. string representing the students password  

**Output**:  boolean value indicating true if student added properly, false otherwise  
Creates a filter which will find a student matching the given email, creates an array of classes to be filled later, creates the corresponding student document and inserts into the database.  
### public bool RemoveStudent(string email)  
**Input**:
1. string representing the email of the student who is to be removed  

**Output**:  boolean value indicating true if student successfully removed, false otherwise  
Creates a filter which will find the student with the given email, and delete said student if the search query produces a result  
### public bool RemoveClassFromStudent(string email, string className)  
**Input**:  
1. string representing the email of the student to have a class removed  
2. string representing the name of the class to be removed  

**Output**: boolean value indicating true if the class removed successfully, false otherwise  
Creates a filter to find the student with the given name, and then retrieves the classes from this student. Checks each of these class names against the inputted class name. Should these names not match, the class is then added to a new list of classes. Once completely traversed, only the non-name inputted classes should be left in the new list. The students class list is then updated, using this newly created class list as input. Upon this successful update, true is returned, false otherwise   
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