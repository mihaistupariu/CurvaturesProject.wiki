Welcome to the CurvaturesProject wiki!

## 1. General description

The aim of the project is to provide a tool for assessing and comparing approaches for computing the Gaussian and the mean curvature for triangle meshes derived from point clouds. This is the software support of the paper _Discrete curvatures of triangle meshes: from approximation of smooth surfaces to
digital terrain data_.

The methods, allowing the computation of  implemented are (see the paper for references): 

1. The Gauss-Bonnet scheme (1) 
2. The Gauss-Bonnet scheme (2)
3. The Euler Theorem 
4. The Tensor Approach
5. Jet Fitting
6. The Normal Cycle Method (1-R,2-R)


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

* Choose the data type. Two choices are possible: (i) point cloud, (ii) smooth surface. Depending on this choice, one needs to provide a suitable data set at the next step.
* Press the button _Load file_ for uploading, from the current directory: For choice (i) a file with the 3D point cloud (x,y,z format). The file has to be a plain text file, with no header. For choice (ii) a plain text file with the smooth function choice and its partial derivatives, by using the syntax of Matlab.
* Provide the x and y limits indicating: for (i) the subset of the point cloud to be considered; for (ii) the range of x and y. Alternatively, for (i) one can chose the implicit limits of the point cloud by checking this option.

### 2.2. Parameters
Besides the input data, one has to indicate as parameter:

* The cell sizes. One has to provide a sequence of (floating points) numbers. Each of them represents a cell size for which the mechanism presented in the paper is applied. It is desirable that the values are suitable for the size of the input point cloud. After entering the values, one has to press 'Enter'; the sorted values will be listed in the console.   

### 2.3. Noise

In the case of smooth surfaces, one can add noise. Two options are possible:

* Random noise. The level of amplitude can be chosen different for x, y and z direction and it is indicated as a fraction of the cell size (for x and y), respectively as value (for z). Multiple levels can be chosen, that is a row vector can be indicated. 
* Predefined noise.


### 2.4. Curvatures

By pressing the button _Compute!_ of the Curvatures panel, the main computation is realized, by calling the function [computeCurvatures](https://github.com/mihaistupariu/CurvaturesProject/blob/master/computeCurvatures.m). 
Depending on the size of the point cloud, on the number of cell sizes considered and of the alpha-values, this might take some time. When all computations are finished, the message 'Curvatures computed!' will appear in the console situated below the Curvatures panel.

If the option 'Yes' is checked in the 'Write to file' panel, the matrices with the values of curvatures will be written as .txt files in the work-space. 

### 2.5. Correlations / Absolute Errors
The panel enables the comparison between curvature methods by using two numerical descriptors: (i) the correlation coefficient; (ii) the absolute error (see the paper for definitions and references). It is structured as follows.

* The left side of the panel: the methods used throughout the paper. 
* The central part "Choose": by checking the box corresponding to a method, that method is considered for comparisons.   
* The right side of the panel "Reference": by checking a method, it is considered as 'reference' for computing the correlations / absolute error. 

By pressing the button _Compute!_ of the Correlations / Absolute Errors panel, the computation of the numerical descriptors is realized, by calling the function [computeCorrelationVector](https://github.com/mihaistupariu/CurvaturesProject/blob/master/computeCorrelationVector.m). When all computations are finished, the message 'Correlations computed!' will appear in the console situated below the Curvatures panel.

If the option 'Yes' is checked in the 'Write to file' panel, the matrices with the values of curvatures will be written as .xlsx files in the work-space. 


### 2.6. Graphics

The Graphics panel enables both the representation of (i) the values of a single curvatures for a selected level of resolution and of (ii) evolution of correlations / absolute errors across the range of resolutions considered.

**Single curvature**
* One has to choose first the cell size (in the edit-box situated in the right side). 
* From the pop-up menus one can choose the type of curvature (Gaussian/mean) and the method to be considered. 
* The 3D view can be improved by choosing a suitable Azimuth and Elevation parameters by filling the text-boxes.
* The toolbar allows zoom-in/zoom-out, 3D-rotations, enabling the color-bar. 
* In the axes-system it is represented the regular grid corresponding to the point cloud, and the color corresponds to the chosen curvature/method.

**Correlations / Absolute Errors**
* One has to choose the type of curvature (Gaussian/mean) and the numerical descriptor considered (correlations / absolute errors). 
* In the axes-system it is represented the variation of the descriptor for the levels of resolution indicated, by taking into account the methods considered for comparisons and the reference method. 

*** 


