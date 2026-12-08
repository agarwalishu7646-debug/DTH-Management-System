DTH Subscription Management System

1. Project Overview

The DTH Subscription Management System is a C++ based project that manages TV channel subscriptions and generates monthly bills for subscribers.

It allows users to manage different channels, create channel packs, combine packs, and calculate subscription bills with 18% GST.

2. Objectives

- To manage TV channel details.
- To create different channel packs.
- To combine multiple packs.
- To manage subscriber details.
- To calculate monthly subscription bills.
- To calculate GST automatically.

3. Technologies Used

- Programming Language: C++
- IDE: Visual Studio Code
- Compiler: G++

4. Concepts Used

1. Structure ("struct")
2. Classes and Objects
3. Constructors
4. Encapsulation
5. Function Overloading
6. Operator Overloading
7. Arrays
8. Loops
9. Conditional Statements
10. Functions

5. Header Files Used

- "iostream" – For input and output operations.
- "string" – For storing text data.
- "iomanip" – For formatting bill output.

6. Main Features

- Channel management
- Entertainment and Sports packs
- Combo pack creation
- Subscriber management
- Channel subscription
- Duplicate channel checking
- Automatic subtotal calculation
- 18% GST calculation
- Monthly bill generation

7. Sample Subscribers

- Aarav Sharma
- Priya Nair
- Rohan Verma

8. Billing Formula

Subtotal = Sum of all subscribed channel prices

GST = Subtotal × 18 / 100

Total Bill = Subtotal + GST

9. How to Run the Project

1. Open the project folder in VS Code.

2. Open the terminal.

3. Compile the program:
   
   "g++ main.cpp -o main.exe"

4. Run the program:
   
   ".\main.exe"

10. Storage

The project stores channel, pack, and subscriber information using structures, classes, and arrays in program memory (RAM). It does not use a database or permanent file storage.

11. Conclusion

The DTH Subscription Management System makes channel subscription and monthly bill calculation easier. It demonstrates important C++ programming and object-oriented programming concepts.