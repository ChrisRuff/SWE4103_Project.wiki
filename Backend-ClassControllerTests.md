In the namespace test, testing the functionality of the ClassController class  
# Functions  
### public void MakeAndRemoveClass()  
#### Code Tested:  
1. RemoveClassAPI(List ClassDTO classes)  
2. AddClassAPI(List ClassDTO classes)  

Creates test classes and a controller. Adds the class, and then attempts to add the class again expecting failure. Deletes the class, and then attempts to delete the class again, expecting failure  
### public void ChangeNotificationFrequency()  
#### Code Tested:  
1. MakeClassAPI(List ClassDTO classes)  
2. GetClass(List ClassDTO classes)  
3. ChangeFreqAPI(List ClassDTO classes)  
4. RemoveClassAPI(List ClassDTO classes)  

Creates test classes and a controller. Retrieves one of the objects and ensures that the initial frequency is equal to the default frequency setting. Sets a new frequency and updates the API. Re-retrieves this class and ensures that the frequency has been properly updated. Finally cleans up by removing the class  