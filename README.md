Logical Expression Truth Table Generator

Project Overview

This is a Java program that evaluates Boolean logical expressions and generates truth tables for three Boolean variables: A, B, and C.

The program evaluates the expression for all 8 possible combinations of these variables and displays the results in a truth table.

Features

Supports three Boolean variables: A, B, and C.

Supports the following logical operators:

NOT (!)
AND (&)
OR (|)

Supports parentheses for grouping expressions.

Generates a complete truth table.

Identifies whether an expression is a Tautology, Contradiction, or Contingent.

Technologies Used

Java
Java Standard Library
Scanner for user input

How to Run

Make sure Java JDK is installed on your computer.

Compile the program using:

javac Main.java

Run the program using:

java Main

Example Input

Enter the expression >>> (A&B)|!C

A   B   C   |   F
-----------------
0   0   0   |   1
0   0   1   |   0
0   1   0   |   1
0   1   1   |   0
1   0   0   |   1
1   0   1   |   0
1   1   0   |   1
1   1   1   |   1

Result >>> Contingent

The program evaluates the expression for all possible combinations of A, B, and C and displays the truth table along with the final classification.

Project Structure

Main.java
README.md

Learning Objectives

This project was developed to practice Boolean algebra, logical operations, loops, recursion, string manipulation, and Java programming fundamentals.

Author

Aytak Rahimi
