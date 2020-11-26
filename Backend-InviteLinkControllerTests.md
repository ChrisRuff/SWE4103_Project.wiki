Contained in the namespace 'test', InviteLinkControllerTests.cs  is implemented to test the functionality of the InviteLinkController class.  
# Functions  
### public void GenerateClassCode()  
#### Code Tested:  
1. RemoveClassAPI(List ClassDTO)  
2. GenerateClassCodeAPI(List ClassDTO)  
3. MakeClassAPI(List ClassDTO)  

Creates a set of test classes and initiates the loggers needed for the testing. First it is attempted to generate a key for a non-existent class, expecting failure. Then a class is made, and it is attempted to generate a key for this class, expecting success. Finally, the class is removed to clean up  
### public void GetClassCode()  
#### Code Tested:  
1. GetClassCodeAPI(List ClassDTO)  
2. RemoveClassAPI(List ClassDTO)  
3. MakeClassAPI(List ClassDTO)  
4. GenerateClassCodeAPI(List ClassDTO)  

Creates a set of test classes and initiates the loggers needed for testing. First attempts to retrieve a class code from an invalid class, expecting failure. Next, attempts to retrieve a class from an invalid key, expecting failure. Finally a class is created and a corresponding key created also, and this key is then retrieved from this class, with success expected. Finally, the class is removed to clean up  