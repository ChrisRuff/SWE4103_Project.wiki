# Components  
Javascript source files creating pieces of the frontend display of the project outside of the app environment to be utilized when building  
## LoaderButton  
Returns a button used to indicate loading while the program is working after handling requests. Here is where the loader specs will be defined such as className and props  
## Seat  
Returns an item used to represent a seat within a grid that is used to display a classroom seating plan. Sets the initial resting state of a seat component to available, displaying the seats grid components on the seat object. Sets up functionality to handle the click action on the seats, as this changes the type of the seat for which each individual seat component represents within the grid. Finally renders this component to be displayed in the grid when called upon  
# Libraries  
Javascript source files implementing response messages outside of the main project program to be called upon during development of the app in order to pass information to the program and user  
## contextLib  
Creates a null context and returns the use of this context upon call  
## errorLib  
Initializes a message to be used as response to an error, and dynamically edits said message in accordance with the error which has been specified along with the call of this library, ultimately returning this aforementioned specified message  
## hooksLib  
A library which is built to handle the event of form fields being used, specifically when it requires the altering of the values indicated in said fields. Deals with this switch upon call due to an event  
