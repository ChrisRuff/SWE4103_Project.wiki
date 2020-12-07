A group of javascript source files which create page containers from which the application pulls in order to have display and functionality within the frontend of the project  
# Home  
### function Home()  
The default function being exported, simply setting up the default homepage for the project, displaying the message 'Attendance Tracker', and below 'An App for SWE4103' as a Home and lander object, respectively  
# Instructor Home  
### function InstructorHome()  
The default function being exported, has multiple tasks, listed below.  
* Retrieves and sets the class roster for any classes applying to the prof. Re-directs to the homepage upon the case of not being able to find a prof.  
* Creates the default class layout to be seen upon class addition. For the situation of a logged in prof having pre-existing classes, functionality is implemented to provide a display for these classes and all corresponding seat types and information via accessing the ClassDTOs and any contained SeatDTOs.  
* In order to make a new class, takes the information for a new class specified by the prof and follows the appropriate Connector channels to add this class to the database and then to the prof themselves. Handles the task of adding seats to the grid view of these classes, including the necessary colors to distinguish types, as well as seat location information display within the seat object on the grid view of the class.  
* In the event of the prof selecting the add class option, deals with providing the prompt for a new class name, providing the needed alert should this class name be found in the database as already existing. Should the new name be acceptable, creates this class using the default seat plan set previously.  
* Sets up the generate class link feature upon successful class addition, adding the required fields and dealing with creating and outputting this random link, and further adds a button to copy this link with the necessary functionality.  
* Implements a 'more options' dropdown menu for expanded functionality including changing the class notification frequency (provides a prompt for a new frequency integer), altering the classes mandatory status (upon confirmation automatically executes and displays results), as well as a remove class option which removes the class from the prof list and database.  
* Upon selecting to edit seat plan shows the required fields and buttons, handling invalid input with appropriate response messages, and asking for confirmation upon attempted application before editing the classes grid information and corresponding layout appearance.  
* Opens the attendance popup on click of the take attendance button, responding with an appropriate error message should a class not be selected previously to this click. Also deals with the needed functionality to close this popup window upon the appropriate click, which includes saving any attendance information which has been processed during the duration of the windows use.  
* Creates an absence object upon the click of a reserved seat in the attendance view, containing the students information as well as the class and date information.  
* Creates a column layout for the roster view for a class, of which include student names and absence dates. Handles the opening of this roster upon the view Roster click, responding with the appropriate message should no attendance data for the class exist, as well as the closing of the roster view page in order to return to the default instructor home view.  
* Translates date data obtained via attendance taking to a more appropriate printable representation to be displayed on the roster when selected  
* Implements pagination functionality to be utilized when amounts of data for the roster exceed the default and/or selected amount of points to be seen per page, including both button click and keyboard shortcut functionality.  

### return (  
* Initializes the layout of the instructor home. Provides a personalized welcome message. Sets up the dropdown menu button and its corresponding menu for a class list. Adds the header buttons such as Add, Submit, Take Attendance and View Roster. Sets up the footer buttons of which Edit Seat Plan and the More Options dropdown menu (containing a list of Set Mandatory, Change Frequency and Remove Class) are included. Adds the generate link button and required field. Upon a link being shown adds the Copy Link button.  
* Initializes the layout of the attendance view. Provides a save button, as well as the selected class display, a date and time display and editing option upon a click, and an Attendance header.  
* Initializes the layout of the roster view. Includes a toolbar with a Roster title, setting up and styling the table containing the data with necessary headers, and finally providing the needed buttons and prompts to finalize the pagination actions, such as arrows and a dropdown 'items per page' list selection.   
# Login  
### function Login()  
The default function being exported, sets the necessary constants and fields to be seen at first entering this page  
### function handleLogout()  
Reset the user authentication to the default false state, remove the current user and type items from local storage and wipe the State Manager to reset for the next login and corresponding actions  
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
The default function being exported. Initializes with null containers the student class list and default class view, presenting this upon login until a student has registered. Deals with receiving a non-null code value for a logged in student, adding prompts asking for enrollment confirmation, and editing the homepage default class view with the added class. Gives appropriate messages upon an invalid code or already registered situation. Sets up class layouts based on rows, columns, and seat types retrieved from the Class DTO's found to be in accordance with the currently logged in student. Creates an appropriate dropdown menu for the student to move between classes. Handles the selection of different classes from this menu. Handles a students attempt to submit a reserved seat selection via a check to ensure the student hasn't already reserved a seat, checking to ensure the student has actually selected a seat to reserve (and returning the appropriate message in the event of a failed check). Furthermore, if the student has done things correctly, prompts them for confirmation and upon this actually reserves the seat for the student. Handles removing a class from a students list upon a class being selected from the dropdown list and remove being clicked. Sets out the layouts which may be needed depending on the status of the student, such as an empty layout, a default layout, and a class layout which is to be established upon a handle select  
### return(  
Initializes the headers and titles which will be displayed upon successful student login including a personalized welcome, as well as the dropdown button which will be used for class select once a student has registered, as well as the remove class button and a default 'There are no classes to display' message  
# EditSeatPlan  
### function EditSeatPlan()  
The default function being exported. Retrieves row and column information from the state manager, initializing a grid view based on this information. Adds the grid co-ordinates onto the seat and pushes this standard layout. Establishes functionality to handle the changing of the x and y values to indicate the size of the seat grid  
### function handleConfirmButtonClick()  
Deals with handling the functionality surrounding the creation of a new class, such as canceling the operation in order to return to the instructor home, submitting the new dimensions and seat selections to be saved, or to delete a class  
### return(  
Sets up and lays out all of the buttons and fields that will be required to display the seat grid editing option. Text fields include the width and height input fields. Buttons include Confirm, Apply and Cancel, and a preview option is also exported to be able to see what the proposed new class layout would look like  
# UnauthenticatedHome  
### function UnauthenticatedHome()  
The default function being exported. Initializes and implements the names for headers that will be needed in this containers presentation, as well as the headers. Deals with the local storage stack issues upon an unauthenticated entry situation, and returns a message the same as that of standard Home.