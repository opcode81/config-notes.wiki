# Configuration

The IDE's file dialogs are extremely slow. To switch to native dialogs, use Help / Edit Custom Properties and add these lines

    sun.awt.windows.useCommonItemDialog=true
    ide.win.file.chooser.native=true

# Initial Project Setup

## Run Configuration Templates

* Python Tests/Autodetect and Python Tests/pytest: Configure additional arguments `-v -s` to see test outputs
* All: Configure working directory to be project root