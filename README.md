# mit-60001-python-assignments
My solutions to programming assignments from the MIT OCW 6.0001 course (Introduction to Computer Science and Programming in Python).

## MIT OCW course 6.0001 Problem Set 1:

## Part A (Calculating down payment) is completed:

Problem solved:
Calculates the number of months required to save up for a 25% down payment on a property.

How it works:
1) Accepts user's input: the house price, initial savings, annual salary, monthly savings rate.
2) Simulates month-by-month capital growth where it grows through annual return and salary contributions.
3) Outputs the amount of months according to the entered data and calculations.

Used syntax:
Input and output of variables, data types and while cycle, arithmetic operations.

## Part B (It is Part A with the addition of the semi year raise) is completed:

Problem solved:
Calculates the number of months required to save up for a 25% down payment, taking into account a semi-annual salary raise every six months.

How it works:
1) Accepts user's input: house price, initial savings, annual return in decimal, starting annual salary, monthly savings rate, semi-annual raise rate.
2) Simulates month-by-month savings growth through investment, monthly salary savings, semi-annual raise in salary.
3) Updates the salary and salary savings  each 6 months,  computes the amount of months required.

Used syntax:
input and output of variables, data types, while cycle, arithmetic operations.

## Part C is completed:

Problem solved:
Finds the required monthly savings rate to save up a 25% down payment within 36 months, taking into account investment return and semi-annual salary raises.

How it works:
1) Accepts user's input: house price, initial savings, annual return in decimal, starting annual salary, semi-annual raise rate.
2) Uses binary search to test candidate monthly savings rates over a 36-month period with semi-annual salary raises and investment returns.
3) Outputs the required monthly savings percentage if possible within 36 months, or reports that it is not possible.

There were used input and output of variables, data types, while cycle, arithmetic operations and bisection search.
