In the namespace 'test', tests the functionality contained within the ProfController program  
# Functions  
### public void AddProf()  
#### Code Tested:  
1. RemoveProf(string email)  
2. AddProfAPI(List<ProfDTO> profs)  

Creates a prof to be added, ensures there is no prof which already exists, and then attempts to add the aforementioned professor  
### public void AddProf()  
#### Code Tested:  
1. RemoveProf(string email)  
2. AddProfAPI(List<ProfDTO> profs)  
3. RemoveProfAPI(List<ProfDTO> profs)  

Creates profs to be added and a corresponding controller. Ensures there are no pre-existing profs of the same description, then adds the previously created prof. Attempts to remove this prof using the API method, expecting success  
### public void GetProfClasses()  
#### Code Tested:  
1. AddProfAPI(List<ProfDTO> profs)    
2. RemoveProfAPI(List<ProfDTO> profs)  
3. AddClassAPI(List<ProfDTO> profs)  
4. GetClassesAPI(List<ProfDTO> profs)  

Creates profs and a corresponding controller, initializing through the API calls. Then attempts to retrieve the classes via API, and tests for accuracy. Finally, cleans up by removing things added  
