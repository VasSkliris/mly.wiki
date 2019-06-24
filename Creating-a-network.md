In this package you can also build simple Deep Neural Networks. Usually changing the parameters of a network can be a pain because you might forget changing one parameter and then you will have to run the network again. To simplify this procedure I simplified the building of such networks using the already simplified Keras functions.

### The functions to use
To follow Keras documentation what we need is `model` object and to do that there are two main functions.
```python
conv_model_1D(parameter_matrix, INPUT_SHAPE, LR)
```

```python
conv_model_2D(parameter_matrix, INPUT_SHAPE, LR)
```

Both of them are creating a convolutional neural network based on the parameter matrix, input shape and learning rate. The difference is that the first creates a network with one dimention as an input and the other one with two dimentional input. 
The main idea is to concentrate all the parameters you need for every layer in one column and create a matrix. Here is an example of input:
```python
CORE =     ['C','C','C','C','F','D','D','DR']
MAX_POOL = [ 2,  0,  0,  2,  0,  0,  0,  0  ]
FILTERS =  [ 8, 16, 32, 64,  0, 64, 32,  0.3]
K_SIZE =   [ 3,  3,  3,  3,  0,  0,  0,  0  ] 

input_shape = (8192,3)
learning_rate = 0.0001

PM=[CORE,MAX_POOL,FILTERS,K_SIZE]
```
