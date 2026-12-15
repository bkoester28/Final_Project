# Final Project


**Due: Before Lecture ?? (9:25 AM)**

*Note 1: Homework Assignment must be completed individually*


# Objective

The theme of this homework is learning to use **and/or statements**.

In this homework we are going to use and statements, or statements, and and/or statements to figure out if a year is a leap year or not. To find out if something is a leap year it must be divisible by 4 but it can not also be divisible by 100. 


The user will provide one year.

Example 1:
If the user provides the year 1990, then the program will return "This is not a leap year."

Example 2:
If the user provides the year 2400, then the program will return "This is a leap year."



## Before you code: A PLAN

I will ask you to **plan before you code.**
If you don't plan the idea before using the keyboard, you might get a bit lost.
If you need any help or want to debug, the FIRST THING I will ask you to show me will be your plan.

  * Your plan can be a diagram of steps, a set of steps written in bullet-points, even using semi-python notes.
  * You should make this before you start editing the program.
  * You should have also considered potential errors in your logic before you start editing the program.

Try coming up with the solution by yourself. If you get stuck, you can check out the **Hints** provided at the bottom of the instructions: a visualization of the series of steps that your program should complete.

## Your Tasks:

For this homework you need to complete three tasks:
  1) Have the user enter a year to check. 
  2) Make the is_leap function to check if it is a leap year or not.
  3) Ask if the user wants to check another year. 
 

Before we explain the tasks, pay careful attention to the following notes and tips.

Also, read ALL of these notes and instructions before you start your work.

\newpage

### Expected printout:

So you understand what we are shooting for, an example run looks like this:

```
Enter a year: 2400
This is a leap year.
Would you like to enter another year (y/n)?: n
```

another example is:

```
Enter a year: 1919
This is not a leap year
Would you like to enter another year (y/n)?: y
Enter a year: 2020
This is a leap year
Would you like to enter another year (y/n)?: n
```



# A Note on passing the tests

All tests are very strict with respect to the format of requested prompts and printouts so pay attention to exactly what is requested and replicate it as exactly as possible.

## Task 1: year

The user must input a year. This means you must define the input as being an integer. 


## Task 2: is_leap

The `is_leap` function has one input parameter and does the following:

### define the function

For this problem, you need to define the function.
It needs one input parameters but it returns one string.
Inside the function, you should do the following:


The actions inside the loop should be:
  1. Check if the year is cleanly divisible (no remainders) of 4.
  2. Check if the year is cleanly divisible (no remainders) of 100. 
  3. Check if the year is cleanly divisible (no remainders) of 400.
  4. Use this information to make one if statement that tests if the year is a leap year. you can do this using and statements, or statements and and/or statements. 



### Testing

We provide three tests to see if the `is_leap` function is correct.



## STEPS TO SOLVE THE HOMEWORK

  1. PLAN your solution in paper
  2. test your paper solution with example year
  3. transcribe your paper solution to python in small increments... running the program as you go to make sure you have not introduced syntax errors
  4. once a full function (task) is finished, you should run the tests to see if the function makes sense logically.


# Grading

  * **IMPORTANT**: If your code does not compile, you get a large poitnt reduction, so make sure you run your code often (to avoid syntax or runtime errors) and you always have it in a "running" state, even if it does not get the desired results.
  * [no grade] If you require assistance with debugging, I will ask for a paper version of your functions with the plans for how you wanted to solve each task.
  * 100% of your your grade will be the percentage of tests you pass.

---

## Grading criteria:

### General
The submission:

  * **IMPORTANT**: If your code does not compile, you get 0% of your grade so make sure you run your code often (to avoid syntax or runtime errors) and you always have it in a "running" state, even if it does not get the desired results.
  * Your grade will be the percentage of tests you pass.
  * You have any imports on the top, you added Docstrings (or -5%),
  * You added a few small but informative comments (or -5%)

  ### Operations

  The program:

    * Passes all 12 tests (or lose ~8% per missed test).

  Note: before submitting, you should check all the boxes that you actually completed like this:

    - [x] this is a checked box

  The submission (check boxes after you complete each step):

    - [ ] you added your name to the top comments of the python file
    - [ ] runs without syntax errors (or -50%)
    - [ ] adds a few small but informative comments (or -5%)
    - [ ] adds docstrings to each function (or -5%)
    - [ ] Passes all tests (or lose points per missed test). If you do not pass all tests, do not check this box
    - [ ] You checked the correct boxes

## Submitting

Submit to your GitHub repositories before the due date/time.
