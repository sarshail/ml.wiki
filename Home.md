
# Support Vector Machine
* **Maximum Margin** classifier
* Binary classifier
* Class Labels are **numeric** (+1 for positive class, -1 for negative class)
* hyper-parameter c
* Most common library: LIBSVM, which 
  * uses sparse vector format (omits inputs with 0 value)
* Kernel functions Types:
* Bullet 1
* Bullet 2
  * Bullet 2a
  * Bullet 2b
* Bullet 3
* * m
  * Linear
  * Gaussian
  * RBF
  * Polynomial
  * Tanh
  * Sigmoid
* Works well with higher dimensional data (lots of features)
* Good for text classification using Linear Kernel: high accuracy with theoretical guarantees, works well with a large number of features/high dimension
* Linear Kernel is good enough for Text classification since most such data is linearly separable. Other kernels give similar results but are more complex. Preferred because simpler and faster)

# Multi-class Classification
Most algorithms are binary (logistic, svm)
* ## One vs All
** Class imbalance. Faster
* ## One vs One
** k(k-1)/2 classifiers. Majority vote. Computationally intensive. 

