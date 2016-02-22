Currently RaPId has four different examples that are included in the repository to show how the tool can be used to find optimal parameters using different techniques.

The examples are located in the ``Examples``-folder of the RaPId base-folder.
1. Cauer Low-pass Analog filter
2. Generator aggregation
3. Line equivalent
4. Mostar

These examples can be run in either GUI or command line mode:
### Running an example in the GUI
1. Start the GUI by typing ``run_rapid_gui`` in the MATLAB command line.
2. Press the button "load container" in the GUI and select the .mat-file with the container for the example that you want to run (typically these are called "example_container.mat" or something similar.)
3. Choose which optimization algorithm that you want to use.
4. You can verify different settings by clicking the button on the left and viewing the window that pop up.
5. You can run the example either using MATLABs internal ODE-solvers or using Simulink.
6. Press run and wait for the optimization procedure to end.
7. Verify the found parameters in the MATLAB command line.

### Running an example in MATLAB command line
All data necessary to run the example can be viewed in the RaPIdObject.
1. Locate the .mat-file with the container for the example that you want to run (typically these are called "example_container.mat" or something similar.)
2. Load the container-file by running the command ``load`` in the MATLAB command line with the parameter being a string containing the (relative) path, filename and file-extension.
3. You should now have ``RaPIdObject`` loaded into the workspace. This is an instance of the RaPIdClass.
4. The ``RaPIdObject``'s properties can be studied using the Workspace editor or from the command line using dot-notation.
5. To run the parameter identification method chosen, type  ``[sol,hist]=rapid(RaPIdObject)`` in the MATLAB command line.
6. After the optimization has finished the results can be viewed in ``sol`` and the history in the structure ``hist``.
