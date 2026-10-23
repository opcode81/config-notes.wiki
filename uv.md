## Installation

    powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

Updating

    uv self update

## Configuring Centralised Storage for uv venvs

This solves an important problem: uv's linking does not work across drives on Windows, so if a project is not on the same drive as the cache, it resorts to copying, causing a lot of unnecessary writes, etc. 

Environment vars:
* `UV_PREVIEW=1` (centralised storage is a preview feature)
* `UV_PREVIEW_FEATURES=centralized-project-envs` (not sure if this is additionally needed)
* `UV_CACHE_DIR=G:\uv\cache`

Then `.venv` directory will only link to the central cache location, but the entire content is in a central location.

## How to stop `uv` from constantly rebuilding or relinking your environment

`uv run` keeps trying to resync/relink and then fails because something else is using the venv.

Why it happens:
- Windows **cannot hardlink files across drives** (e.g., cache on `C:` but project/venv on `D:`).
- uv installs packages at the **file level** (wheels → many files in `site-packages`), so it wants file-level linking.
- **Directory junctions don’t solve this** (they’re directory-level only).

## Solution: Run commands without syncing/mutating the env

~~~powershell
uv run --no-sync <command>
~~~

### Additionally: Bypass `uv run` entirely during dev loops

Activate the venv and run tools directly:

~~~powershell
.venv\Scripts\activate
pytest
~~~

### Recommended workflow
- When dependencies change: `uv sync`
- Day-to-day (tests, scripts, tooling): `uv run --no-sync …` (or activate venv and run normally)


## Why uv is terrible

* `uvx` cannot install a consistent environment for the application, because
  * it ignores the Python version requirement in pyproject.toml; you essentially get a random version, which could be entirely incompatible (and not even allow depenendency resolution); see [unresolved issue from 2024](https://github.com/astral-sh/uv/issues/8206#issuecomment-4113536371) and [issue from 2025](https://github.com/astral-sh/uv/issues/14110)
  * it ignores the `uv.lock` file, rendering the lock file mostly pointless. If you want well-defined dependencies, you have to pin everything directly in pyproject.toml and forget the lock mechanism even exists; see [unresolved issue from 2024](https://github.com/astral-sh/uv/issues/5815)
* `uv run --directory <path> <myapp> [myargs]` changes the working directory to `<path>`, making it impossible to run a CLI tool that is intended to run from wherever it was called (normal CI usage)
* `uvx` cannot run an application that uses resources outside the source folder. Therefore, one is forced to artificially move all resources (e.g. images) to a source folder. The tool dictates directory structure in ways that aren't reasonable.
* It centrally installs Python base installations to root locations (e.g. `C:\PythonXXX` on Windows) by default. Very invasive.
* Its default behaviour is to recreate the environment for *every* execution (see above). This is not only unusual (as other tools take the opposite approach of separating env creation/update from executions *using* the env), it also creates some rather severe problems:
  * It causes recreations and the respective executions to fail whenever an application using the environment is already running, because files are locked and therefore cannot be recreated.
  * If it fails to apply its linking approach for environment creation (e.g. different drives on Windows), it falls back to copying very large files *every single time*, over and over again. This actively destroys SSDs.
* [minor] One cannot install a tool and have it reference a dynamic location (such as a git branch), making the tool auto-update. This leaves no truly convenient ways for users to run an application from such a dynamic location directly via uv. `uvx --from git+http://... <myapp>` is quite cumbersome for something you do a lot.