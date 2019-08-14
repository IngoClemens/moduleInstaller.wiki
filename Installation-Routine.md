The following list outlines the steps of the installation.

* Read the _module.cgf_ file to determine how the module should be set up. If this file is missing the default values will be used (see module.cfg for more information).
* Ask, if the installation should proceed.
* Display the license agreement which is located in the same folder as the installer. If the license file is missing this part gets skipped. Declining the license ends the installation.
* Give the option to do a simple or custom installation or create a module file only.
    - The **simple installation** method removes existing files silently and installs at the default path.
    - The **custom installation** allows for creating backups of existing files and lets the user choose the installation path and module file path. 
    - Creating a **module file only** is for advanced installations in custom studio environments. The generated module file is only meant as a template and aimed for users who know how to manually install modules.
* Check for a previous installation of the module. For this only the default Maya module locations are taken into account. Additional custom locations are ignored. If the MAYA_APP_DIR variable is set this path will be included for the process as well.
    - If a previous module is found offer to delete the files.
    - If the files should not get deleted ask if a backup should be created. In this case the .mod file and the module folder are being moved to a new folder named after the module and the current time. This backup folder is located where the module has been found.
    - If creating a backup is declined the installation ends.
* Display the path where the module will be installed.
* Ask, if the provided path should be used.
* If an alternative path should be used display a list of previously used install paths. Also give the option to enter a new path.
* In case of a custom path let the user provide a new path. This path also gets stored in a file located in the users temp directory.
* Display the path where the module file will be installed.
* Ask, if the provided path should be used.
* If an alternative path should be used display a list of previously used install paths. Also give the option to enter a new path.
* In case of a custom path let the user provide a new path. This path also gets stored in a file located in the users temp directory.
* Create the .mod file at the module path and copy the module files.
* A log file gets created and saved in the same location as the installer.