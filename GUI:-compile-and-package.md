# Compiling and packaging

## Creating a MATLAB package manually

1. ~~Comment the line in the GUI code (`MitC_app.mlapp`) that reads: `path = addpath('bin','modules','plotting')`~~
2. Change version number `MitC_app.mlapp` (in code and in message field)
3. Start Package App unders APPS
3. Select `MitC_app.mlapp` as the main file
4. Set application name to: "MitC"
5. Set company to: "TU Delft"
6. Set version number
7. Add GUI screenshot 
8. Set logo 
9. Select MATLAB products: _Optimization Toolbox_ and _Statistics and Machine Learning Toolbox_
10. Set Output folder to package directory in the repository
11. Package app
12. Undo step #1
13. Test the package by installing it in Matlab

## Steps to compile the application
1. Start Application Compiler