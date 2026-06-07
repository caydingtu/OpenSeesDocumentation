# AGENTS.md

## Cursor Cloud specific instructions

OpenSeesDocumentation is a **Sphinx static documentation site** for OpenSees. There are no long-running application services, databases, or Docker containers.

### Services

| Service | Required | Command | Port |
|---------|----------|---------|------|
| Sphinx HTML build | Yes (primary dev workflow) | `make html` | N/A |
| Local preview server | Optional | `python3 -m http.server --directory build/html 8000` | 8000 |

### Standard commands

See `README.md` for the canonical setup and build flow:

```bash
pip install -r requirements.txt
export PATH="$HOME/.local/bin:$PATH"   # if sphinx-build is not on PATH
make html
```

- **Build output:** `build/html/`
- **Release (maintainers):** `make release` copies build output into `docs/` for GitHub Pages
- **Lint:** none configured
- **Tests:** no unit test suite; `make html` is the validation step (same as CI in `.github/workflows/sphinx.yml`)
- **Optional checks:** `make linkcheck`, `make doctest`

### Gotchas

- `sphinx-build` is installed to `~/.local/bin` via `pip install --user`; add that directory to `PATH` if `make html` fails with "sphinx-build: command not found".
- `make html` exits 0 with Sphinx warnings (missing images, RST syntax issues in some pages). CI still builds successfully with warnings.
- Do **not** edit files under `docs/` in PRs; change `source/` `.rst` files instead.
- Read the Docs uses Python 3.10 and pinned deps in `source/requirements.txt`; local dev typically uses root `requirements.txt`.
