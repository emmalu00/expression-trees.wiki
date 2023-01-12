## typedef struct tnode (TREE)
_TREE_ represents an expression tree. Each _TREE_ can either be a leaf node (which holds a number)or a non-leaf node (which holds an operator).

 
## Methods 

`TREE* create_singleton(int d)`

creates a new singleton (no children) tree to hold an integer data value

`void inorder(TREE* tree, char* buffer)`

does an inorder traversal on the given tree, and writes the traversal in the given buffer

`void preorder(TREE* tree, char* buffer)`

does a preorder traversal on the given tree, and writes the traversal in the given buffer

`typedef void (*trav_fn)(TREE* tree, char* buffer)`

defines a function pointer type called "trav_fn" for a function that takes a tree and character buffer, and that writes a traversal for the tree to the buffer

`int evaluate(TREE* tree)`

returns the evaluation of the expression represented by the given expression tree

`void free_tree(TREE* t)`

releases all the memory allocated for the given tree