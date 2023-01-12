## Associated Structs

### typedef struct snode (NODE)
_NODE_ represents a node in a stack. The data field is type _TREE_ (defined in tree.h).

### typedef struct STACK
_STACK_ represents a stack of type _TREE_. top is the first _NODE_.

## Methods 

`STACK* init_stack(void)`

init_stack creates and returns a new stack object

`void push(STACK* s, TREE* d)`

adds a value to the top of the given stack

`TREE* pop(STACK* s)`

removes and returns the top value (tree) on the given stack

`void free_stack(STACK* s)`

frees all nodes on stack s

*** 
## Associated Structs

### typedef struct snode (NODE)
_NODE_ represents a node in a stack. The data field is type _TREE_ (defined in tree.h).

### typedef struct STACK
_STACK_ represents a stack of type _TREE_. top is the first _NODE_.

## Methods 

`STACK* init_stack(void)`

init_stack creates and returns a new stack object

`void push(STACK* s, TREE* d)`

adds a value to the top of the given stack

`TREE* pop(STACK* s)`

removes and returns the top value (tree) on the given stack

`void free_stack(STACK* s)`

frees all nodes on stack s