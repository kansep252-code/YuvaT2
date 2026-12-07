PROJECT REPORT
WINDOWS FORMS CALCULATOR APPLICATION USING C#

Week 2 Assignment

Project Title: Windows Forms Calculator Application

Programming Language: C#

Development Environment: Microsoft Visual Studio

Framework: Windows Forms (.NET)

Submitted By: ______________________

Roll Number: ______________________

Course / Department: ______________________

Submitted To: ______________________

Submission Date: ______________________

1. INTRODUCTION

The Windows Forms Calculator Application is a simple desktop application developed using C# programming language and Windows Forms in Microsoft Visual Studio.

The main purpose of this project is to develop a user-friendly calculator that performs basic arithmetic operations such as addition, subtraction, multiplication, and division.

This project demonstrates the practical implementation of Graphical User Interface (GUI) development, event-driven programming, and user interaction using C#.

2. OBJECTIVES OF THE PROJECT

The main objectives of this project are:

To understand Windows Forms application development.
To design a simple and user-friendly calculator interface.
To implement basic arithmetic operations.
To understand event handling in C#.
To implement clear and delete functionalities.
To handle errors such as division by zero.
To improve practical programming and debugging skills.
3. SOFTWARE AND HARDWARE REQUIREMENTS
3.1 Software Requirements
Operating System: Windows 10 / Windows 11
Programming Language: C#
IDE: Microsoft Visual Studio
Framework: Windows Forms (.NET)
Platform: .NET 6 or later
3.2 Hardware Requirements
Computer or Laptop
Minimum 4 GB RAM
Dual-core processor or higher
Minimum 500 MB free storage space
4. PROJECT DESCRIPTION

The calculator application provides a graphical interface where users can enter numbers and perform mathematical calculations.

The application consists of a display textbox and several buttons.

The number buttons allow users to enter numeric values. Arithmetic operator buttons allow users to select mathematical operations.

The equal button calculates the result, while the clear button resets the calculator. The delete button removes the last entered digit.

The application also supports decimal values and prevents division by zero.

5. USER INTERFACE DESIGN

The calculator interface is designed to be simple, attractive, and easy to operate.

The following components are included:

Component	Purpose
Display TextBox	Displays numbers and results
Number Buttons (0–9)	Enter numeric values
Addition (+)	Performs addition
Subtraction (-)	Performs subtraction
Multiplication (*)	Performs multiplication
Division (/)	Performs division
Equal (=)	Displays the calculation result
Clear (C)	Resets the calculator
Delete (DEL)	Removes the last digit
Decimal (.)	Enters decimal values

Different colors are used for arithmetic operators and functional buttons to make the interface more understandable.

6. IMPLEMENTATION AND PROGRAMMING LOGIC

The calculator is developed using C# and Windows Forms.

The user interface is created programmatically using Windows Forms controls such as Button and TextBox.

The program uses variables to store the first number, second number, and selected arithmetic operator.

The application uses event handlers to perform operations when users click buttons.

6.1 Number Button Event

The NumberButton_Click event handles number button clicks.

When a user clicks a number button, the selected number is displayed in the calculator textbox.

6.2 Operator Button Event

The OperatorButton_Click event stores the first number and selected arithmetic operator.

The available operators are addition, subtraction, multiplication, and division.

6.3 Equal Button Event

The EqualButton_Click event performs the selected arithmetic operation.

A switch statement is used to identify the selected operator and calculate the result.

6.4 Decimal Button Event

The DecimalButton_Click event allows users to enter decimal numbers.

The application checks whether a decimal point already exists before adding another one.

6.5 Clear Button Event

The ClearButton_Click event resets the calculator.

It clears the stored numbers, selected operator, and display value.

6.6 Delete Button Event

The DeleteButton_Click event removes the last digit entered by the user.

This allows users to correct incorrect numeric input.

7. ERROR HANDLING

Error handling is an important part of this application.

The following error-handling techniques are implemented:

Division by Zero: The application checks whether the second number is zero before performing division. If it is zero, an error message is displayed.
Numeric Validation: The TryParse method is used to check whether the displayed value can be converted into a valid number.
Input Management: The application prevents multiple decimal points in a single number.
Clear Functionality: The clear button resets all stored calculation values.

These techniques improve the reliability and usability of the application.

8. TESTING AND RESULTS

The calculator application is tested using different mathematical operations and input conditions.

Test Case	Input	Expected Result
Addition	10 + 5	15
Subtraction	20 - 8	12
Multiplication	6 * 4	24
Division	20 / 5	4
Decimal Addition	2.5 + 1.5	4
Division by Zero	10 / 0	Error Message
Clear Function	Press C	0
Delete Function	123 DEL	12

The test cases demonstrate that the calculator performs the required arithmetic operations and handles basic error conditions.

9. CHALLENGES FACED

During the development of this project, some challenges were encountered:

Designing the calculator interface using Windows Forms.
Managing button click events.
Storing numbers and arithmetic operators.
Performing calculations using conditional and switch statements.
Handling decimal values.
Preventing division by zero.
Resetting the calculator correctly after calculations.

These challenges were addressed through proper event handling, debugging, and conditional statements.

10. ADVANTAGES OF THE APPLICATION
Simple and user-friendly interface.
Performs four basic arithmetic operations.
Supports decimal numbers.
Includes clear and delete functionalities.
Handles division-by-zero errors.
Demonstrates event-driven programming.
Easy to understand and modify.
11. FUTURE ENHANCEMENTS

The calculator can be improved by adding the following features:

Keyboard input support.
Percentage calculations.
Square root functionality.
Calculation history.
Memory functions.
Improved graphical design.
Scientific calculator operations.
12. CONCLUSION

The Windows Forms Calculator Application was successfully developed using C# and Microsoft Visual Studio.

This project provided practical knowledge of Windows Forms application development, graphical user interface design, and event-driven programming.

The application performs basic arithmetic operations, supports decimal values, and handles common errors such as division by zero.

Overall, this project helped improve programming skills and provided a better understanding of developing desktop applications using C#.

13. REFERENCES
Microsoft Learn – C# Documentation: https://learn.microsoft.com/en-us/dotnet/csharp/
Microsoft Learn – Windows Forms Documentation: https://learn.microsoft.com/en-us/dotnet/desktop/winforms/
Microsoft Visual Studio Documentation: https://learn.microsoft.com/en-us/visualstudio/

END OF REPORT
