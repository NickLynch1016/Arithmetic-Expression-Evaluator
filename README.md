# Arithmetic Expression Evaluator

## Overview

A Java-based arithmetic expression evaluator developed as part of a Data Structures and Algorithms course. The application processes mathematical expressions using Stack and Queue Abstract Data Types (ADTs), converts infix expressions into postfix notation, and evaluates the resulting expressions.

## Features

- **Expression Tokenization:** Separates mathematical expressions into individual operands and operators.
- **Parenthesis Validation:** Checks expressions for balanced parentheses.
- **Infix-to-Postfix Conversion:** Converts mathematical expressions into postfix notation using a stack.
- **Operator Precedence:** Handles multiplication and division before addition and subtraction.
- **Postfix Evaluation:** Evaluates postfix expressions using a stack.
- **Exception Handling:** Detects division-by-zero errors.

## Data Structures

- **Stack ADT:** Used to manage operators during expression conversion and evaluate postfix expressions.
- **Queue ADT:** Stores postfix expressions in the correct evaluation order.

## Technologies Used

- Java
- Abstract Data Types (Stacks and Queues)
- Data Structures and Algorithms
- JUnit 4

## Project Structure

- `src/` – Sample driver program for testing the evaluator.
- `submit/` – Main implementation and JUnit test files.
- `lib/` – Required Java libraries and dependencies.
- `.vscode/` – VS Code project settings.
- `.gitignore` – Specifies files excluded from version control.

## Dependencies

- `itsc2214.jar` – Course-provided data structures library.
- `junit-4.13.2.jar` – Unit testing framework.
- `hamcrest-core-1.3.jar` – JUnit supporting library.

## Testing

The project includes JUnit tests covering:

- Parenthesis validation
- Expression tokenization
- Infix-to-postfix conversion
- Operator precedence
- Postfix evaluation
- Division-by-zero exception handling

## Getting Started

1. Clone this repository.
2. Open the project folder in Visual Studio Code.
3. Ensure the required JAR dependencies in `lib/` are included in the Java project configuration.
4. Run the JUnit tests using the VS Code Testing panel.

## Learning Outcomes

- Applied Stack and Queue ADTs to a practical programming problem.
- Implemented expression conversion and evaluation algorithms.
- Practiced Java programming and object-oriented design.
- Developed and executed unit tests using JUnit.