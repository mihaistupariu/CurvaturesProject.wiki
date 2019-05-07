Welcome to the CurvaturesProject wiki!

## 1. General description

The aim of the project is to provide a tool for assessing and comparing approaches for computing the Gaussian and the mean curvature for triangle meshes derived from point clouds. This is the software support of the paper _Discrete curvatures of triangular meshes that approximate smooth surfaces: The case of digital terrain data_.

The methods, allowing the computation of  implemented are (see the paper for references): 

1. The Gauss-Bonnet scheme (1) 
2. The Gauss-Bonnet scheme (2)
3. The Euler Theorem 
4. The Tensor Approach
5. Jet Fitting
6. The Normal Cycle Method
7. The Integral Approach

Besides the methods for triangle meshes, the application provides values for curvatures of the associated regular grids.

The package provides two functionalities:

* to compute and to represent graphically the values for each curvature by considering the methods listed above;
* to compare the curvatures by computing two numerical descriptors: (i) the correlation coefficient; (ii) the absolute error

The code was developed with Matlab R2014b. 
 
 
***

## 2. The Graphical User Interface 

The user can directly run the Graphical User Interface ([main_GUI.m](https://github.com/mihaistupariu/CurvaturesProject/blob/master/main_GUI.m)) (provided that all other scripts are saved in the same folder). The GUI is structured in five panels:

### 2.1. Input data
One firstly has to provide the input data to be processed:

* Press the button _Load file_ for uploading, from the current directory, a file with the 3D point cloud (x,y,z format). The file has to be a plain text file, with no header.
* Provide the x and y limits indicating the subset of the point cloud to be considered. Alternatively, one can chose the implicit limits of the point cloud by checking this option.

### 2.2. Parameters
Besides the input data, two types of parameters have to be indicated:

* The cell sizes. One has to provide a sequence of (floating points) numbers. Each of them represents a cell size for which the mechanism presented in the paper is applied. It is desirable that the values are suitable for the size of the input point cloud. After entering the values, one has to press 'Enter'; the sorted values will be listed in the console.   
* The value(s) of the alpha-factor, used in the Integral Approach method. One has to provide a sequence of (floating points) numbers. After entering the values, one has to press 'Enter'; the vector of alpha-values will be listed in the console.

### 2.3. Curvatures

By pressing the button _Compute!_ of the Curvatures panel, the main computation is realized, by calling the function [computeCurvatures](https://github.com/mihaistupariu/CurvaturesProject/blob/master/computeCurvatures.m). 
Depending on the size of the point cloud, on the number of cell sizes considered and of the alpha-values, this might take some time. When all computations are finished, the message 'Curvatures computed!' will appear in the console situated below the Curvatures panel.

If the option 'Yes' is checked in the 'Write to file' panel, the matrices with the values of curvatures will be written as .txt files in the work-space. 

### 2.4. Correlations / Absolute Errors
The panel enables the comparison between curvature methods by using two numerical descriptors: (i) the correlation coefficient; (ii) the absolute error (see the paper for definitions and references). It is structured as follows.

* The left side of the panel: the methods used throughout the paper. 
* The central part "Choose": by checking the box corresponding to a method, that method is considered for comparisons. In the case of the integral approach, one has to fill the alpha-values to be taken into account in the editable box.  
* The right side of the panel "Reference": by checking a method, it is considered as 'reference' for computing the correlations / absolute error. In the case of the integral approach, one needs to provide the alpha-value directly in the box - it is expected that the value is consistent, otherwise the last checked method is considered as reference.

By pressing the button _Compute!_ of the Correlations / Absolute Errors panel, the computation of the numerical descriptors is realized, by calling the function [computeCorrelationVector](https://github.com/mihaistupariu/CurvaturesProject/blob/master/computeCorrelationVector.m). When all computations are finished, the message 'Correlations computed!' will appear in the console situated below the Curvatures panel.

If the option 'Yes' is checked in the 'Write to file' panel, the matrices with the values of curvatures will be written as .xlsx files in the work-space. 


### 2.5. Graphics

The Graphics panel enables both the representation of (i) the values of a single curvatures for a selected level of resolution and of (ii) evolution of correlations / absolute errors across the range of resolutions considered.

**Single curvature**
* One has to choose first the cell size (in the edit-box situated in the right side). 
* From the pop-up menus one can choose the type of curvature (Gaussian/mean) and the method to be considered. 
* If the Integral Approach is envisaged, one has to provide first the alpha-value and then to choose "Integral Approach" from the pop-up menu.  
* The 3D view can be improved by choosing a suitable Azimuth and Elevation parameters by filling the text-boxes.
* The toolbar allows zoom-in/zoom-out, 3D-rotations, enabling the color-bar. 
* In the axes-system it is represented the regular grid corresponding to the point cloud, and the color corresponds to the chosen curvature/method.

**Correlations / Absolute Errors**
* One has to choose the type of curvature (Gaussian/mean) and the numerical descriptor considered (correlations / absolute errors). 
* In the axes-system it is represented the variation of the descriptor for the levels of resolution indicated, by taking into account the methods considered for comparisons and the reference method. 

*** 

## 3. Back-end: code and functionalities

### 3.1. The pre-processing stage - preparation of the triangle mesh
The aim of this stage is to generate a triangle mesh on the basis input data (point cloud and x,y-limits) is 


### 3.2. Curvature computation


### 3.3. Correlations / Absolute Errors

### 3.4. Graphics

