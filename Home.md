## Background
An expression tree is a binary tree used for representing arithmetic expressions. 

For example, the expression:
> 3 + ((5+9)*2)

would yield the following expression tree:

![](https://media.geeksforgeeks.org/wp-content/uploads/expression-tree.png)

Note that leaves are always operands (numbers, in this case), and non-leaf nodes are always operators (+, -, *, /).

Using an expression tree, an expression can be written in infix, postfix, or prefix notation by doing an inorder, postorder, or preorder traversal. In prefix notation, operators go BEFORE what they are operating on. In postfix notation, operators go AFTER what they are operating on.

For example, consider the the infix expression:
> 3 + 4 * (12 - 1)

The prefix expression would be: 
> + 3 * 4 – 12 1

The postfix expression would be: 
> 3 4 12 1 - * +

## Program Description
This is a program in C that gets a postfix expression from the user along with the user’s choice on whether to convert to prefix or infix. The program then builds an expression tree representing the expression and uses that expression tree to complete the desired conversion. It also prints the evaluation of the original expression (by using the expression tree). _**All of the main logic in the program is done in project4.c**_

## Running the Program
The program compiles through the command line with the following statement: 

`make`

This will produce the executable **_project4.c_**

The program will then run through the command line with the following statement:

`./project4 inputFile`