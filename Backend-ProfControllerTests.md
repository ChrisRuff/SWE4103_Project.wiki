In the namespace 'test', tests the functionality contained within the ProfController program  
# Functions   
### public void AddProf()  
#### Code Tested:  
1. RemoveProf(string email)  
2. AddProfAPI(List ProfDTO profs)  
3. RemoveProfAPI(List ProfDTO profs)  

Creates profs to be added and a corresponding controller. Ensures there are no pre-existing profs of the same description, then adds the previously created prof. Attempts to remove this prof using the API method, expecting success  
### public void RemoveProf()  
#### Code Tested:  
1. RemoveProf(string email)  
2. AddProfAPI(List ProfDTO profs)  
3. RemoveProfAPI(List ProfDTO profs)  

Creates profs and a corresponding controller, and then removes a professor using RemoveProf from the DatabaseConnector. Then attempts to add and remove professors, checking to see that things were transferred properly  
### public void AddAndLoginProf()  
#### Code Tested:  
1. RemoveProf(string email)  
2. AddProfAPI(List ProfDTO profs)  
3. LoginProf(List ProfDTO profs)  

Creates test profs and a corresponding controller. Ensures there is not already a prof occupying a location, then adds a test prof, ensuring success. Attempts to re-add this prof, anticipating failure. Then tries to login this prof to assure proper credentials, looking for success.  
### public void GetProfClasses()  
#### Code Tested:  
1. AddProfAPI(List ProfDTO profs)    
2. RemoveProfAPI(List ProfDTO profs)  
3. AddClassAPI(List ProfDTO profs)  
4. GetClassesAPI(List ProfDTO profs)  

Creates profs and a corresponding controller, initializing through the API calls. Then attempts to retrieve the classes via API, and tests for accuracy. Finally, cleans up by removing things added  
