## Welcome to the Deep Learning Framework wiki!
This wikipage documents the construction of the deeplearning framework.<br> 
The framework has been implemented in the python file **autogradient.py**. This file consists of 3 classes.
* Tensor class
* graph class
* op class

### Tensor Class
This class file consists of the following variables:
1. child 
2. parent
3. value
4. grad

### graph Class
This class file implements the backpropagation. It takes in the variable to be differentiated, the variables wrt to which the function should be differentiated as input for initialization.<br>
The member function **get_grad()** retrieves the gradients. It is necessary to use the member function **recomute_graph()** to recompute the cost function after the updating any values of the Tensor objects.
 
### op Class
This class implements the math functions mentioned in the readme file numpy style. Instead of _np.'mathfunction'_ use _op.'mathfunction'_.