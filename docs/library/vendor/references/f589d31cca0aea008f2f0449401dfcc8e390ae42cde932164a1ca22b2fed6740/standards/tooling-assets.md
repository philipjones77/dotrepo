# Repository Tooling Setup and Asset Templates

This is the adoption procedure for the [lint/format standard](tooling.md) and
[Pylance/Pyright standard](python-analysis.md). Use it when setting up another repository or
bringing an existing one under the shared policy. The specialist standards own the rules; this
procedure specifies files, commands, editor setup, and evidence of successful adoption.

New asset bundles include `standards/tooling/`, with manifest hashes for the curated templates.
Source checkouts provide the same files at the paths below. Use one pinned source revision or asset
release throughout; older releases may omit some templates. Assets supply configuration, not an
installed environment or automatic configuration replacement.

## 1. Merge the Configuration

| Source checkout                      | Asset path relative to `standards/tooling/` | Consumer destination                           |
| ------------------------------------ | ------------------------------------------- | ---------------------------------------------- |
| `tools/pyproject.example.toml`       | `pyproject.example.toml`                    | Merge tool sections into root `pyproject.toml` |
| `.editorconfig`                      | `.editorconfig`                             | Root `.editorconfig`                           |
| `.mdformat.toml`                     | `.mdformat.toml`                            | Root `.mdformat.toml`                          |
| `.pymarkdown.json`                   | `.pymarkdown.json`                          | Root `.pymarkdown.json`                        |
| `tools/editor-settings.example.json` | `editor-settings.example.json`              | Merge into `.vscode/settings.json`             |
| `tools/requirements-dev.txt`         | `requirements-dev.txt`                      | `tools/requirements-dev.txt`                   |
| `tools/requirements-types.txt`       | `requirements-types.txt`                    | `tools/requirements-types.txt`                 |
| `tools/lint_repo.py`                 | `lint_repo.py`                              | Optional adapted `tools/lint_repo.py`          |

Preserve existing project metadata, build-system configuration, dependencies, and unrelated editor
settings. Keep any unmodified vendored originals identifiable; apply reviewed configuration at the
consumer destinations. The neutral starter omits references-specific legacy/import exceptions.
Review these choices explicitly:

- Set Ruff's `target-version` and Pyright's `pythonVersion` to the supported minimum runtime
  version. A newer development interpreter does not silently raise the project's runtime minimum.
- Replace illustrative `src`, `tests`, and `tools` roots with every maintained source/test root. Use
  the same intended Python scope in local commands, CI, and Pyright's `include`; inspect actual
  selected files.
- Exclude generated, vendored, or unmaintained code narrowly. Do not copy this library's broad
  historical `status`, `inbox`, or import-bootstrap exceptions into ordinary application code.
- Resolve competing `ruff.toml`, `.ruff.toml`, nested tool configurations, and `pyrightconfig.json`
  before claiming root configuration is authoritative. Document intentional per-package overrides.
- Install an importable project normally. Add `extraPaths` only for real import roots required by
  the project's layout, relative to the configuration file; do not add personal absolute paths.

Ruff owns Python lint, formatting, and imports. Pylance supplies editor analysis; pinned Pyright
supplies reproducible CLI type checking. mdformat owns Markdown formatting and PyMarkdown owns its
lint rules. Keep overlapping formatter/save actions disabled for the relevant language.

The optional copied lint driver is a reference implementation. It assumes `tools/lint_repo.py`,
checks this library's `src`/`tools` roots, and selects this library's Markdown trees. Adapt those
choices before using it. The direct commands below work without adopting that driver.

## 2. Create the Development Environment

Use Python 3.12 or newer for the development tools. Create a native environment inside the consumer;
do not copy a virtual environment from this repository. The example uses `.venv`, which should be
ignored by version control. From the consumer root, on Windows:

```powershell
python -m venv .venv
.venv/Scripts/python.exe -m pip install -r tools/requirements-dev.txt -r tools/requirements-types.txt
```

On POSIX, use `.venv/bin/python`. Install the consumer's runtime and test dependencies into the
environment too. For an installable package, this may include
`.venv/Scripts/python.exe -m pip install -e .`; use its documented dependency groups or requirements
as appropriate. Lint requirements alone do not supply imports required for useful type analysis or
tests. Do not copy the references library's combined workflow requirements into an unrelated
project.

Provision a supported, explicitly versioned Node runtime for Pyright, particularly in CI. The Python
wrapper can download Node or use an available executable; an implicit download is not a reproducible
runtime pin. Verify Python, Ruff, Pyright, and Node versions and run `python -m pip check` using the
chosen environment. The requirements files pin direct tool versions, not a fully hashed transitive
lock. Follow the consumer's dependency-lock policy for stronger reproducibility.

## 3. Configure the Editor

Install the Microsoft Python and Pylance extensions and the Ruff extension. Merge the shipped editor
example, then use **Python: Select Interpreter** to choose this consumer's environment. The
references checkout's `.venv-lint` name is not required in other repositories. A folder-relative
`python.defaultInterpreterPath` is optional; changing it does not replace an existing explicit
interpreter selection. Check notebook kernels separately where applicable.

The editor example selects Pylance workspace diagnostics and default server mode, Ruff's native
server, Ruff-only explicit-save fixes/import organization, and Ruff formatting. It also sets:

- `ruff.configurationPreference` to `filesystemFirst`, so file rules take precedence over
  conflicting editor rule settings;
- `ruff.importStrategy` to `fromEnvironment`, to prefer the environment's Ruff installation;
- `python.analysis.autoSearchPaths` to `false`, so implicit editor-only import roots do not conceal
  a missing shared import configuration.

Ruff can fall back to its bundled executable. Inspect its output channel for the actual executable,
version, and configuration; compare with the pinned CLI. Record the Pylance extension version when
diagnostics differ. Do not claim live editor parity from the settings file alone. The
[Ruff settings documentation](https://docs.astral.sh/ruff/editors/settings/) describes this fallback
and configuration precedence. For a multi-root workspace, review window-scoped native-server
settings in the workspace file as well as each folder's resource-scoped configuration.

Keep shared analysis rules in `[tool.pyright]`. Do not add an `autoSearchPaths` key there: the
pinned Pyright configuration parser does not accept it; the editor setting and explicit shared
import roots serve different purposes. Pylance does not use every CLI environment setting or
`.env`/`PYTHONPATH` behavior. Use the selected interpreter and a verified package/import layout,
then compare a full CLI run. See
[Microsoft's Pylance/Pyright guidance](https://github.com/microsoft/pylance-release/blob/main/USING_WITH_PYRIGHT.md).

## 4. Run the Same Checks Locally and in CI

For a consumer with maintained Python under `src`, `tests`, and `tools`, plus `README.md` and
`docs`:

```powershell
.venv/Scripts/python.exe -m ruff check src tests tools
.venv/Scripts/python.exe -m ruff format --check src tests tools
.venv/Scripts/python.exe -m mdformat --check README.md docs
.venv/Scripts/python.exe -m pymarkdown --config .pymarkdown.json scan --recurse README.md docs
.venv/Scripts/python.exe -m pyright --project pyproject.toml --pythonpath .venv/Scripts/python.exe --outputjson
```

Run the consumer's documented tests after these checks. Replace example paths consistently; do not
create empty directories merely to make commands succeed. For scientific records, generated
Markdown, or vendored documentation, select reviewed Markdown files or narrowly exclude them using
an adapted driver. Formatting such material blindly can damage notation.

Pass `.pymarkdown.json` explicitly, as shown; relying on default discovery can apply different
rules. Use `ruff check --show-files src tests tools` to inspect Python selection, and PyMarkdown's
`scan --list-files --recurse README.md docs` to inspect its scope. The Pyright JSON output records a
machine-readable diagnostic inventory; preserve its exit code. In the pinned Python wrapper, JSON
mode also avoids an optional online version-notification check without suppressing type diagnostics.

Pyright's normal exit status gates errors; add `--warnings` when the project also gates warnings.
Review configuration warnings on stderr as well as JSON diagnostics: an unsupported configuration
key can produce a warning while the checker still exits successfully. A tool starting is not proof
that it accepted every setting.

For local repairs, `ruff check --fix src tests tools` applies safe fixes and
`ruff format src tests tools` formats Python. `mdformat README.md docs` formats the selected prose.
Review the diff and rerun checks and relevant tests. Do not enable unsafe Ruff fixes by default, and
do not use mutating fix commands in the required CI check.

CI provisions the declared Python and Node versions, installs the same pinned tools and real project
dependencies, and runs the same checks against the full declared scope. On a POSIX worker, replace
the executable above with `.venv/bin/python`; alternatively use `python` after explicitly activating
the intended environment. Fail on tool errors and disallowed diagnostics, retain useful logs, and
avoid `continue-on-error` or success-forcing shell suffixes for required checks.

A clean Python consumer makes Pyright a required check immediately. A repository with existing debt
may adopt a documented staged rollout: record affected paths, diagnostics, owner, and completion
criteria; review new diagnostics on changed code. The references repository's diagnostic-only type
inventory is a local exception, not a portable default. Do not downgrade `standard` to
`off`/`basic`, hide maintained paths, or globally ignore missing imports to obtain a passing result.

## Adoption Record

Record the source revision or asset release and manifest digest, adopted standards, local config
paths, Python/Node/tool versions, runtime installation command, maintained roots, exceptions, and
exact local/CI check commands. Adoption is validated when those checks actually inspect the declared
files and pass, with separately recorded type debt where applicable. A copied file, green editor
window, or successful empty-scope run is insufficient evidence.

Update templates and pins through an explicit reviewed refresh. Review configuration differences,
rerun checks and tests, and preserve project-specific choices. A document build must not silently
download policy, replace configurations, or update development tools.
