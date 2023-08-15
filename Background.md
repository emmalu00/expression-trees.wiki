An expression tree is a binary tree used for representing arithmetic expressions. 

For example, the expression:
> 3 + ((5+9)*2)

would yield the following expression tree:

![](https://media.geeksforgeeks.org/wp-content/uploads/expression-tree.png)

Note that leaves are always operands (numbers, in this case), and non-leaf nodes are always operators (+, -, *, /).

Using an expression tree, an expression can be written in infix, postfix, or prefix notation by doing an inorder, postorder, or preorder traversal. In prefix notation, operators go BEFORE what they are operating on. In postfix notation, operators go AFTER what they are operating on.

For example, consider the the infix expression:
> 3 + 4 * (12 - 1)

The prefix expression would be: `+ 3 * 4 – 12 1`

The postfix expression would be: `3 4 12 1 - * +`
