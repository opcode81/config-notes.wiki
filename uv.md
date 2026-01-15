## How to stop `uv` from constantly rebuilding or relinking your environment (Windows, projects not on C:)

Use this when `uv run` keeps trying to resync/relink and then fails because something else is using the venv.

### Why it happens
- Windows **cannot hardlink files across drives** (e.g., cache on `C:` but project/venv on `D:`).
- uv installs packages at the **file level** (wheels → many files in `site-packages`), so it wants file-level linking.
- **Directory junctions don’t solve this** (they’re directory-level only).

### Fix 1: Force “copy mode” so uv stops trying to link
This makes the env independent (more disk, slower installs, far fewer lock/link issues):

~~~powershell
setx UV_LINK_MODE copy
~~~

Open a new shell (required for `setx`), then rebuild once:

~~~powershell
uv sync
~~~

### Fix 2: Stop `uv run` from touching the environment in your hot loop
Run commands without syncing/mutating the env:

~~~powershell
uv run --no-sync <command>
~~~

### Optional: Bypass `uv run` entirely during dev loops
Activate the venv and run tools directly:

~~~powershell
.venv\Scripts\activate
pytest
~~~

### Recommended workflow
- When dependencies change: `uv sync`
- Day-to-day (tests, scripts, tooling): `uv run --no-sync …` (or activate venv and run normally)
- Keep `UV_LINK_MODE=copy` if your env and uv cache are on different drives
