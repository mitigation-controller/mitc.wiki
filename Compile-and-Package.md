**Important:** Make sure to create a release branch for compiling and packing the application.

## Steps to package the application

1. Change version number in the file `MitC_app.mlapp` (line 36)
1. Start `Package App` unders the tab APPS
1. Select `MitC_app` as the main file
1. Set application name to: "MitC" (If prompted to overwrite existing package, select yes)
1. Set company to: "Technische Universiteit Delft"
1. Set version number
1. Add GUI screenshot (in folder `/doc`)
1. Set logo (icon next to name, log can be found in `/doc` folder)
1. Select MATLAB products: _Optimization Toolbox_ and _Statistics and Machine Learning Toolbox_
1. Set Output folder to package directory in the repository
1. Package app
1. Test the package by installing and running it in Matlab (if you run the app while being in the directory containing the  `MitC_app.mlapp` file, an error occurs.)

## Steps to compile the application
1. Start the App `Application Compiler` (can be installed via `Get More Apps`)
1. Select `MitC_app` as the main file
1. Change name to `MitC`
1. Set version number
1. Set company to: "Technische Universiteit Delft"
1. Set logo (icon next to name)
1. Set splash screen to icon
1. Add _"Mitigation Controller (MitC): an automated risk-mitigation tool for construction projects"_ as Summary
1. Package app
1. Rename the file `MyAppInstaller_web` to `MitC setup.exe` (in `for_redistribution` folder) 
1. Move `MitC setup.exe` to the `installer` directory in the repo
1. Delete other compiled files
1. Test the installer 
