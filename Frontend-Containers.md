A group of javascript source files which create page containers from which the application pulls in order to have display and functionality within the frontend of the project  
# Home  
### function Home()  
The default function being exported, simply setting up the initial format for the project environment. Initializing the required buttons, headers, menus and messages which are to be seen upon entering the project  
# Instructor Home  
### function InstructorHome()  
The default function being exported, setting the styles, themes and alignments of the container. Sets the page titles, establishes the row and column layout, displaying a grid based on these specified for a class, or the default otherwise. Displays the seat types in the grid based on what is stored in the ClassDTO for the designated prof and their corresponding classes in the database. Uploads this layout with the seat types included. Sets up the options to make a new class through column and row assignment, and add seats in these classes based on the inputted values and onClick results for individual seats. Creates a More Options button, which contains within the option to edit the notification frequency of a class, and handles the use of this functionality. Displays the list of the professors classes in dropdown form. All of the aforementioned is displayed upon successful instructor login.  
### return(
Initializes the buttons which will be the gate to the functionality of this container, including a dropdown button, add and submit buttons, as well as buttons for editing and other options. Also specifies the headers and layout for this container.   
# Login  
### function Login()  
The default function being exported, sets the necessary constants and fields to be seen at first entering this page  
### function validateForm()  
Ensures the email and password forms have been filled to a satisfactory level  
### handleSubmit(event)  
*Async*  
Called upon an indicated event (login button being clicked), will check for an appropriate credential set and handle the outcome of this check accordingly, be it re-direction to the appropriate homepage, or an error display suggesting mismatching credentials 
### return(  
Initializes the form groups and labels for username and password, as well as control labels, the student or professor selection option, and finally the login button  
# NotFound  
### function NotFound()  
The default function being exported, simply presents a container with the message stating Sorry, Page not Found!  
# Signup  
### Signup()  
The default function being exported, sets constants and form fields for the base case of the container to capture the needed information for signup, such as name, email, password and confirm password  
### validateForm()  
Ensures the email and password forms have been sufficiently entered, as well as ensuring the password matches a previously confirmed password    
### handleSubmit(event)  
*Async*  
Upon the happening of a specified event (the submission of signup information) shows as loading while implementing a database call to create a new user, and upon completion ends loading      
### function renderForm()  
Creates form groups and the corresponding control for the fields of name, email, password and confirm password. Also the selection forms to differentiate an account creation between professor and student. Within each items given form group, there is the appropriate corresponding call to handle the submission of a completed form  
# StudentHome  
### function StudentHome()  
The default function being exported. Initializes with null containers the student class list and default class view, presenting this upon login until a student has registered. Sets up class layouts based on rows, columns, and seat types retrieved from the Class DTO's found to be in accordance with the currently logged in student. Sets out the layouts which may be needed depending on the status of the student, such as an empty layout, a default layout, and a class layout which is to be established upon a handle select  
### return(  
Initializes the headers and titles which will be displayed upon successful student login, as well as the dropdown button which will be used for class select once a student has registered  
# EditSeatPlan  
### function EditSeatPlan()  
The default function being exported. Retrieves row and column information from the state manager, initializing a grid view based on this information. Adds the grid co-ordinates onto the seat and pushes this standard layout. Establishes functionality to handle the changing of the x and y values to indicate the size of the seat grid  
### function handleConfirmButtonClick()  
Deals with handling the functionality surrounding the creation of a new class, such as canceling the operation in order to return to the instructor home, submitting the new dimensions and seat selections to be saved, or to delete a class  
### return(  
Sets up and lays out all of the buttons and fields that will be required to display the seat grid editing page, such as number of rows, number of columns, add and submit buttons. Also initializes the mapping of the physical grid itself on this page  
# UnauthenticatedHome  
### function UnauthenticatedHome()  
The default function being exported. Initializes and implements the names for headers that will be needed in this containers presentation, as well as the headers and other messages wanted to be displayed upon a failed login leading to a lack of authentication.