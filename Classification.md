# Decision Tree
# Bayes
# Support Vector Machine  
## 1. Linear SVM Classification
linear separable 

(1) 
a simple case——two-class problem,data set (![][X_i],![][y_i]), ![][X_i] is the set of training tuples and ![][y_i_epsilon]

training tuples are 2-D
A separating hyperplane is written as
     
  ![][hyperplane]

then rewrite it
  
  ![][rehyper]

and the weights can be adjusted so that the hyperplanes define the 'sides' of the margin can be written as

  ![][H1]
  
  ![][H2]

combine the H1 and H2:

  ![][H1_H2] 


(2) optimize the MMH with Lagrange mutiplier - [Lagrange mutiplier](https://en.wikipedia.org/wiki/Lagrange_multiplier)


[X_i]: https://latex.codecogs.com/gif.latex?X_i
[y_i]: https://latex.codecogs.com/gif.latex?y_i
[y_i_epsilon]: https://latex.codecogs.com/gif.latex?y_i\epsilon\begin{Bmatrix}&space;&plus;1,-1&space;\end{Bmatrix}
[hyperplane]: https://latex.codecogs.com/gif.latex?W\cdot&space;X&space;&plus;&space;b&space;=&space;0
[rehyper]: https://latex.codecogs.com/gif.latex?w_0&space;&plus;&space;w_1x_1&plus;&space;w_2x_1=0
[H1]: https://latex.codecogs.com/gif.latex?H1%3Aw_0&plus;w_1x_1&plus;w_2x_2%5Cgeq1%20%5C%2C%20%5C%3B%20for%20%5C%21%20%5C%3B%20%5C%3B%20y_i%3D&plus;1
[H2]: https://latex.codecogs.com/gif.latex?H2%3Aw_0&plus;w_1x_1&plus;w_2x_2%5Cleq%20-1%20%5C%2C%20%5C%3B%20for%20%5C%21%20%5C%3B%20%5C%3B%20y_i%3D-1
[H1_H2]: https://latex.codecogs.com/gif.latex?y_i%28w_0&plus;w_1x_1&plus;w_2x_2%29%5Cgeq%201%2C%5Cforall%20i



## 2. Nonlinear SVM Classification
linear inseparable

attach

references  
[机器学习之支持向量机算法-csdn](https://blog.csdn.net/woaixuexihhh/article/details/84699647)

[SVM (Support Vector Machine) — Theory](https://medium.com/machine-learning-101/chapter-2-svm-support-vector-machine-theory-f0812effc72)