Welcome to the CurvaturesProject wiki!

## General description

The aim of the project is to provide a tool for computing and comparing several curvature methods in the case of triangle meshes derived from point clouds. This is the software support of the paper _Discrete curvatures of triangular meshes that approximate smooth surfaces: The case of digital terrain data_.

The methods implemented are (see the accompanying paper for references): 

1. The Gauss-Bonnet scheme (1) 
2. The Gauss-Bonnet scheme (2)
3. The Euler Theorem 
4. The Tensor Approach
5. Jet Fitting
6. The Normal Cycle Method
7. The Integral Approach

Besides the methods for triangle meshes, the application provides values for curvatures for the associated regular grids.

The package provides two functionalities:

* to compute and to represent graphically each curvature by considering the methods listed above;
* to compare the curvatures by computing two numerical descriptors: (i) the correlation coefficient; (ii) the absolute error

The code was developed with Matlab R2014b. 
 
 
***

## Graphical User Interface 

The Graphical User Interface ([main_GUI.m](https://github.com/mihaistupariu/CurvaturesProject/blob/master/main_GUI.m)) is structured in five panels:

### Input data

### Parameters

### Curvatures

### Correlations / Absolute Errors

### Graphics

***

## Code 