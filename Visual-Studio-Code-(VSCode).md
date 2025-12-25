# Critical Extensions

* Eclipse Keymap

# Settings

* Enable Settings Sync: Gear Icon (bottom left) / Sign in to sync settings

* Project tree view indentation: Set `workbench.tree.indent` to a higher value (e.g. 20)

# Create a Workspace

For serious development, create a workspace by opening a folder and then saving the session as a workspace (`.code-workspace` file).

# Working With Conda Virtual Environments

To select the interpreter, open settings with Ctrl+Shift+P and type "interpreter" to find the option "Python: Select Interpreter".

For conda venvs to activate correctly when running scripts with the **Python** extension, configure this setting

    "python.terminal.activateEnvironment": true, 

in the workspace JSON settings (search with Ctrl+Shift+P).

When using the **Jupyter** extension for notebooks, environments work out of the box.

# Setting the PYTHONPATH

Setting the path is necessary when, for example, using a `src` folder to contain library code.

When using the **Python** extension, add a file called `.env` to the workspace directory which contains the PYTHONPATH declaration as it would appear in a shell script, i.e.

    PYTHONPATH=/path/to/workspace/src

Then point the Python extension to the .env file by adding a setting to the workspace JSON  and furthermore configure the terminal environment (for script executions) to have the environment variable (as the former applies only to the IDE as such):

   		"python.envFile": "${workspaceFolder}/.env",
		"terminal.integrated.env.windows": {
			"PYTHONPATH": "${workspaceFolder}/src",
		},

When using the **Jupyter** extension, setting the PYTHONPATH seems to be impossible, so one way to fix it is to start VSCode within an environment that has the environment variable already set, e.g. via a shell script like this one, which also directly opens the matching workspace:

    export PYTHONPATH=/C/Users/Domini~1/dev/ai/sensai/src
    code sensAI.code-workspace 

# Remote Development

1. Install the extension `Remote Development`
2. Open a remote Project: Command palette (Ctrl+Shift+P): `Remote-SSH: Connect to Host...`