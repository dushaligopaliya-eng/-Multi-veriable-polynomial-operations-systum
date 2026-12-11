# -Multi-veriable-polynomial-operations-systum
A menu-driven C project that performs Addition, Subtraction, and Multiplication of multivariable polynomials using 2D arrays and basic DSA concepts.
# Multi-Variable Polynomial Operations System
### DSA Mini Project | C Language

## 1. Introduction
The Multi-Variable Polynomial Operations System is a menu-driven project developed using C language. It performs mathematical operations on polynomials containing two variables, X and Y.

The main purpose of this project is to understand how Data Structures can be used to store and process mathematical expressions.

## 2. Project Features
This project provides the following options:

- **Enter Polynomials:** Takes coefficients and powers of X and Y from the user.
- **Display Polynomials:** Displays the entered polynomials in mathematical form.
- **Addition:** Adds similar polynomial terms.
- **Subtraction:** Subtracts similar polynomial terms.
- **Multiplication:** Multiplies coefficients and adds the powers of variables.
- **Exit:** Closes the program.

## 3. Data Structure Used
A **Two-Dimensional Array** is used to store polynomial terms.

- Row represents the power of X.
- Column represents the power of Y.
- Each position stores the coefficient.

For example, in `3x²y`, coefficient 3 is stored at `p[2][1]`.

## 4. Main Programming Concepts
- Arrays
- Functions
- Loops
- Conditional Statements
- User Input
- Menu-Driven Programming

## 5. Functions Used

| Function | Work |
|---|---|
| `input()` | Takes polynomial input. |
| `display()` | Displays polynomial terms. |
| `calculate()` | Performs mathematical operations. |
| `main()` | Controls the program and menu. |

## 6. Example

First Polynomial: `3x²y + 2xy²`

Second Polynomial: `2x²y + 4xy²`

**Results:**
- Addition: `5x²y + 6xy²`
- Subtraction: `x²y - 2xy²`
- Multiplication: `6x⁴y² + 16x³y³ + 8x²y⁴`

## 7. Limitations
- Maximum three terms in each input polynomial.
- Input powers are limited from 0 to 5.
- Division operation is not included.

## 8. Conclusion
This project helps us understand the practical use of two-dimensional arrays, functions and loops in DSA. It makes polynomial calculations easier and shows how programming can solve mathematical problems.

**Project Type:** DSA Mini Project  
**Programming Language:** C
