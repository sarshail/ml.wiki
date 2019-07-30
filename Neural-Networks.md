# Neuron: logistic unit

Input: [x0, x1, x2, x3]
Weights: [w0, w1, w2, w3]
Sum: x0*w0 + x1*w1 +x2*w2 + x3*w3
Activation function = g(sum) where g(z) = 1 / (1 + e^-z)

activation value on each hidden unit =  sigmoid function applied to the linear combination of inputs

# Back propagation
Back propagation basically takes the output you got from your network, compares it to the real value (y) and calculates how wrong the network was (i.e. how wrong the parameters were)
It then, using the error you've just calculated, back-calculates the error associated with each unit from the preceding layer (i.e. layer L - 1)
This goes on until you reach the input layer (where obviously there is no error, as the activation is the input)
These "error" measurements for each unit can be used to calculate the partial derivatives
Partial derivatives are the bomb, because gradient descent needs them to minimize the cost function
We use the partial derivatives with gradient descent to try minimize the cost function and update all the Ɵ values
This repeats until gradient descent reports convergence

" back propagation
Algorithm used to minimize the cost function, as it allows us to calculate partial derivatives!"

# Autoencoder
An autoencoder is a type of artificial neural network used to learn efficient data codings in an unsupervised manner.[1][2] The aim of an autoencoder is to learn a representation (encoding) for a set of data, typically for dimensionality reduction, by training the network to ignore signal “noise”. Along with the reduction side, a reconstructing side is learnt, where the autoencoder tries to generate from the reduced encoding a representation as close as possible to its original input, hence its name
