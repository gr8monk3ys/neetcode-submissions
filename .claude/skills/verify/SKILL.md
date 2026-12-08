---
name: verify
description: Runs the pytest suite over the hand-written leetcode/ practice problems and checks the new-problem scaffolder still starts.
---

# Verify the practice repo

There is no app or server here: the runnable parts are the tests under `leetcode/` and
`tools/new_problem.py`.

1. Install pytest (the only dev dependency):

   ```bash
   pip install -r requirements-dev.txt
   ```

   On a machine with `uv` and no virtualenv, skip the install and prefix the commands below
   with `uv run --no-project --with-requirements requirements-dev.txt`.

2. Run the suite from the repo root (`pyproject.toml` sets `testpaths = ["leetcode"]` and
   ignores `leetcode/templates`):

   ```bash
   pytest
   ```

   Expect every test to pass, ending in a line like `4 passed in 0.27s`. The count grows with
   each problem added; a failure or a collection error is what matters.

3. Check the scaffolder parses its arguments without writing anything:

   ```bash
   python3 tools/new_problem.py --help
   ```

   Expect a usage line starting `usage: new_problem.py` and exit code 0.

Nothing keeps running, so there is nothing to stop. `make clean` removes the caches.
