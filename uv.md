## How to move uv’s cache to a different drive (Windows)

Use this if your projects/venvs are on `D:` (or another drive) and you want uv’s cache there too.

### 1) Choose a cache directory on the target drive
Pick a path on the **same drive as your projects**, for example:

- `D:\uv-cache`

### 2) Set the cache location
Set the environment variable:

~~~powershell
setx UV_CACHE_DIR "D:\uv-cache"
~~~

> `setx` only affects **new shells**, so close and reopen your terminal.

### 3) Verify
Check that uv sees the new location:

~~~powershell
uv cache dir
~~~

It should print the path you set.

### 4) Rebuild once (recommended)
After changing the cache location, resync the environment:

~~~powershell
uv sync
~~~

### Notes
- Putting the cache on the same drive as your venv allows **hardlinking** to work.
- If you still want maximum stability instead of speed, combine this with:
  - `UV_LINK_MODE=copy`
  - `uv run --no-sync …`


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
