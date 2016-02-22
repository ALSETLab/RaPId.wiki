## What is RaPId?
**iTesla RaPId** (a recursive acronym for "**Ra**pid **P**arameter **Id**entification") utilizes different optimization and simulation techniques to provide a framework for model validation and calibration of any kind of dynamical systems, but specifically catered to power systems. The foundation of RaPId is the MATLAB environment which is necessary for processing the available measurements and for the simulation of the Modelica model as an FMU. Simulation of the Modelica model is carried out using the FMI Toolbox for MATLAB, which can be used with or without Simulink. Within the MATLAB environment, RaPId provides the user with different functionalities, such as the set-up of the optimization problem, access to different solvers to simulate the model, and automatation of the parameter optimization process (the “calibration”) so that the model is not only validated (i.e. satisfying the error allowed in an objective function) but also calibrated (i.e. the error of the objective function is minimized by finding optimal parameters).

## What can RaPId offer you?

The user is provided with a Graphical User Interface (GUI) which can be used to set-up the model validation and calibration task. More advanced users, such as researchers, can take benefit of the modular design of RaPId which allows the use of the command line interface via MATLAB scripts, the inclusion of dedicated optimization routines (by extending RaPId's source code), and the formulation of different optimization problems.

RaPId has been designed with the researcher in mind: to give maximum flexibility and efficiency to develop methods and derive tools for model validation, calibration and correction. The spirit of RaPId is that other researchers will use it and contribute to its features – as such, RaPId is distributed as an Open Source Software.

What RaPId becomes in the future is up to you, the researcher or engineer that needs freedom and flexibility to put your creativity in action, and if RaPId makes this happen, please share it with all of us by contributing with your developments!


## What can you do for iTesla RaPId?
### Cite us in your Publications
If you use RaPId in your work or research, all we ask you in exchange is that you cite the following papers. You are also welcome to submit your contributions (modifications to RaPId or examples) using GIT.

- Luigi Vanfretti, Maxime Baudette, Achour Amazouz, Tetiana Bogodorova, Tin Rabuzin, Jan Lavenius and Francisco Gomez Lopez, "RaPId: A modular and extensible toolbox for parameter estimation of Modelica and FMI-complaint models - Part I: Software Architecture and Development," to be submitted, Elsevier Software X, 2015.
- L. Vanfretti, T. Bogodorova, and M. Baudette, “Power System Model Identification Exploiting the Modelica Language and FMI Technologies,” 2014 IEEE International Conference on Intelligent Energy and Power Systems, June 2-6, 2014, Kyiv, Ukraine. Download paper [here](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=6874164).
- L. Vanfretti, T. Bogodorova, and M. Baudette, “A Modelica Power System Component Library for Model Validation and Parameter Identification,” 10th International Modelica Conference 2014, Lund, Sweden, Mar. 10 – 12, 2014. Download paper [here](http://www.ep.liu.se/ecp_article/index.en.aspx?issue=96;article=126).

### Improve Rapid

- Report Bugs: please help us improve RaPId by using the [Issues](https://github.com/SmarTS-Lab/iTesla_RaPId/issues) facility to report bugs.
+ If you are familiar with GIT, and want to be involved in the development (from bug fixes, to anything else!)
  + Please create your own fork of this repository and use GIT to contribute using pull-requests.
  + The contribution guideliness can be found in the Community WIKI [under construction](https://github.com/SmarTS-Lab/iTesla_RaPId/wiki/project-and-community).
