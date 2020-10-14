A group of javascript source files which create page containers from which the application pulls in order to have display and functionality within the frontend of the project  
# Home  
### function Home()  
The default function being exported, simply setting up the initial format for the project environment. Initializing the required buttons, headers, menus and messages which are to be seen upon entering the project  
# Login  
### function Login()  
The default function being exported, sets the necessary constants and fields to be seen at first entering this page  
### function validateForm()  
Ensures the email and password forms have been filled to a satisfactory level  
### handleSubmit(event)  
*Async*  
Called upon an indicated event (login button being clicked), will connect and sign the user in  
### return(  
Initializes the form groups and labels for username and password, as well as control labels and finally the login button  
# NotFound  
### function NotFound()  
The default function being exported, simply presents a container with the message stating Sorry, Page not Found!  
# Signup  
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