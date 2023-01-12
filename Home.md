## Background
An expression tree is a binary tree used for representing arithmetic expressions. For example, the expression **_3 + ((5+9)*2)_** would yield the following expression tree:

![](https://media.geeksforgeeks.org/wp-content/uploads/expression-tree.png)

Note that leaves are always operands (numbers, in this case), and non-leaf nodes are always operators (+, -, *, /).
We can also write arithmetic expressions in prefix or postfix notation. In prefix notation, operators go BEFORE what they are operating on. In postfix notation, operators go AFTER what they are operating on.

The infix expression 3 + 4 * (12 - 1) can be written as: 
> Prefix: + 3 * 4 – 12 1

> Postfix: 3 4 12 1 - * +

Once we have an expression tree, we can write it in either infix, postfix, or prefix notation by doing an inorder, postorder, or preorder traversal on the tree.

A postorder traversal is done by:

> If the current tree isn’t empty:

> Recursively traverse to the left subtree

> Recursively traverse to the right subtree

> Visit/print the data for the current tree

We can similar to an inorder traversal by putting the “visit/print the data for the current tree” in between the two recursive calls. A preorder traversal can be done by putting the “visit/print the data for the current tree” before the two recursive calls.

## Program Description
This is a program in C that gets a postfix expression from the user along with the user’s choice on whether to convert to prefix or infix. The program then builds an expression tree representing the expression and uses that expression tree to complete the desired conversion. It also prints the evaluation of the original expression (by using the expression tree). _**All of the main logic in the program is done in project4.c**_

## Running the Program
The program compiles through the command line with the following statement: 

`make`

This will produce the executable **_project4.c_**

The program will then run through the command line with the following statement:

`./project4 inputFile`