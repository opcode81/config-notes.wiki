# Configuration (with detached environments)

* set `PIXI_HOME` to the location where you want to store stuff
* edit `$PIXI_HOME/config.toml` and configure the envs location, e.g.

      detached-environments = "I:/pixi/envs"

See docs [here](https://pixi.sh/latest/reference/pixi_configuration/#detached-environments)

# Usage in IntelliJ/PyCharm

For activation to work, projects must add the dependency pixi-pycharm

    pixi add pixi-pycharm

In the IDE, then add a *conda* env, adding the shim it adds as the conda executable.
See docs [here](https://pixi.sh/latest/ide_integration/pycharm/)