A javascript program importing React use states to setup the signup container for the frontend  
# Functions  
### Signup()  
The default function being exported, sets constants and form fields for the base case of the container  
### validateForm()  
Ensures the email and password forms have been sufficiently entered, as well as ensuring the password matches a previously confirmed password  
### validateConfirmationForm()  
Ensures the specified field has been sufficiently filled  
### handleSubmit(event)  
*Async*  
Upon the happening of a specified event, shows as loading while implementing a database call to create a new user, and upon completion ends loading  
### handleConfirmationSubmit(event)  
*Async*  
Upon the happening of a specified event, will be utilized if users are to be emailed upon successful signup  
### renderConfirmationForm()  
Creates a control label (Confirmation Code), a help block (Please Check your Email for the code), as well as form grouping and control which combines with a loader button to create the confirmation page for the signup container  
### function renderForm()  
Creates form groups and the corresponding control for the fields of email, password and confirm password, along with a large submit loader button. Within each items given form group, there is the appropriate corresponding call to handle the submission of a completed form    