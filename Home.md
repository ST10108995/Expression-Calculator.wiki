# Welcome to the Expression-Calculator Wiki!

This page contains the documentation for my Expression Calculator application.

## Executive Summary

I wanted to create a calculator application using Visual Studio and C#, however, when I began to research how to create one I realised that many, if not all, of the sources I came across for how to build a calculator using C# did it the same way. The GUI would take a single input from the user, store it as a variable, use a mathematical operator, and then take another input from the user. Finally, it would take both inputs and convert them into a numeric variable type such as an integer, float or double and run it through the built-in mathematics functions in C# to produce an answer. This is all well and good, but this way of calculating an equation is old-fashioned and does not account for many of the user errors that may occur during the process. What if the user cannot remember what the initial value they entered was? What if the user wishes to change or correct a mistake in the calculation? What if the user wants to enter an unspecified number of inputs and find the result using the BODMAS system of calculating the sum of a multitude of numbers? The sources I found for how to build a calculator using C# do not account for any of these conditions. So I wanted to create a calculator application that does.

_Firstly_, I will list all the functional and non-functional requirements of the calculator application.

_Secondly_, I will list the tools I used to create and research how to go about creating a calculator application that can fulfil all the necessary requirements.

_Thirdly_. I will list all the problems I encountered while attempting to create the application.

_Finally_, I will do a brief overview of the general functionality of the calculator application and how the user is meant to make use of it

## Functional Requirements: 
The application must have basic mathematical functionality. It should be able to take numeric inputs and the four basic mathematical operators from the user in a GUI form and output the correct answer when an 'equals to' button is pressed. The kicker is that the input needs to be a single expression created by the user and the answer must take into account the mathematical BODMAS rules. The application should allow the use of brackets and decimal points for the decimal numerical system. The results of the expression must be displayed in a text field and neither the input text field nor the results text field can accept any characters not directly captured by a button on the GUI form. The application needs to allow the user to make corrections to the expression even after the result is displayed.

## Non-functional Requirements: 
The application must have an 'off' switch which when clicked shuts down the application. All buttons, inputs and outputs need to be clear and visible to the user. The application can have a 'clear all' button which when clicked clears both the input and results text fields so that the user may begin a new expression.

## Tools Used: 
- Visual Studio was used as an IDE and code editor
- XML was used to facilitate the Graphical User Interface(GUI) portion of the application
- W3Schools was used to learn how the functionality was meant to be implemented
- StackOverflow was used as a main source of coding research


## Problems Encountered:

1. Brackets, while recognised by C# and Visual Studio as mathematical operators, did not function as intended. They were not adhering to the BODMAS system and so a function needed to be created to first accept the brackets as sub-string separators.
2. The way in which the application was planned to be used conflicted with the basic operations of the C# coding language. Each number could not be stored in an individual variable because there is an indefinite number of variables that the user would want to enter. So I implemented the 'Evaluation' function which stored all numbers entered and assigned them indexes in an array list separated by operators. Each operator had to be directly assigned as a sub-string separator.

## General Functionality:

When the program is run a GUI of a calculator is displayed.  If the user attempts to enter a '0' more than once, the program will not allow it. An indefinite number of numeric characters can be entered along with operators to create a mathematical expression. If the user attempts the enter an operator two or more times, the program regards this as an instance of a double sub-string separator and therefore will return an error. When the 'correction' button is pressed, the program will delete the character in the last index of the expression. This can be done multiple times until there are no characters left in the expression, even if a result is already in the results text box. The 'clear' button clears both the input and results text boxes so that the user can start a new equation fresh. When the 'off' button is clicked, the application shuts down.