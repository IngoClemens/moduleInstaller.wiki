All three installer files can be run with a double-click.

**install_macOS.command**
This is an executable shell script with a command extension for macOS.

**install_linux64.desktop**
This is an executable linux desktop file which calls the _install_macOS.command script_. Therefore, when providing an installer for Linux both files (_install_linux64.desktop_ and _install_macOS.command_) must be present.

**install_win64.bat**
The executable batch script for Windows.