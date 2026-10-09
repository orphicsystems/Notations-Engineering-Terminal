# NCP files supplied 8 October 2026

Six files were uploaded into this Cloud Agent session after `gh repo clone` could not see `atomtrapping/Notations-Control-Protocol`. They are not a git checkout. No commit SHA was attached to the upload. The `src/` tree and tests were not included, so `net doctor` and `pytest` were not run. The local evaluation procedure is now in [the hub quickstart](../docs/quickstart.md).

Hub baseline for this note: `atomtrapping/Notations-Engineering-Terminal` `main` `1ae14febf66ed194bca46ab950de53cd1e9438b5`.

## File identity

| Uploaded name | Apparent role | SHA-256 |
| --- | --- | --- |
| `README_7d80.md` | NCP README | `5e786605eaae64776cba84d1566a5f8d9e786011cb66b9a9cc49b34ed3e9533b` |
| `pyproject_e8cd.toml` | package metadata | `73acd1c21d391f068ba378888826e72321d045210e38ff3381772d13a91ff9e5` |
| `compose_4470.yaml` | local compose service | `e9fcaefc48840ee68f8312ba95bab8595ec939eaad6cdbe4837dd43cf371ae47` |
| `TECHNICAL_REFERENCE_593f.md` | earlier NET technical reference | `dc90969f2839b7358fc88a40afc752f2af17c754206fbf3bcd2721419128fca9` |
| `.gitattributes_031e` | text eol and binary marks | `8d75fbed0329d55480242ea79c61cbdd3da312c700298bfba9572b81ec325cc6` |
| `.gitignore_d36d` | local artifacts and private working paths | `144784d9a6fc9e74f854c7172758e5bbed7faccee643e68d10b3c7c04ce371c8` |

## What the README states

Repository review date printed in the file: 7 October 2026. It says these are source references, not a new qualification report.

| Reference in the README | Commit named there |
| --- | --- |
| `main` baseline | `0374076695475669188d61698e4656ced2263e01` |
| Draft PR #219 reviewed head | `26ffb9c06dec36c2357300b581fff7f415a1d1a0` |

That `main` baseline is the same commit the Kent brief already names. It is not the later integrated candidate `751d25cdc3b5210fd115ab92a41cb4330e429573` from the 8 October stack handoff. These uploads must not be treated as that integrated tree.

The README says NCP continues the project previously named Notations Engineering Terminal. The distribution name remains `computational-instrumentation-workbench`. The Python package remains `ciw`. On the reviewed `main` metadata, the installed commands are `net` and `ciw`. The `ncp` alias is described as present only at the PR #219 development revision, not in the reviewed `main` package metadata.

The README quickstart is `python -m pip install .`, then `net doctor --profile core`, `net catalog`, and `net start --output-dir results/first-use-001`. It says that run is synthetic and is not external-provider or physical qualification.

## What the package file shows

From the uploaded `pyproject.toml`:

- Project name `computational-instrumentation-workbench`, version `0.1.0`.
- Requires Python `>=3.11`.
- Direct dependencies: `numpy==2.4.3`, `websockets==16.0`.
- Console scripts: `ciw` and `net` only. No `ncp` script. That matches the README's statement about reviewed `main` metadata.
- `project.urls` for Repository, Documentation, and Issues point at `atomtrapping/Notations-Engineering-Terminal`, not `atomtrapping/Notations-Control-Protocol`.
- Optional `plsr` extra pins `Parameterized-Lyapunov-Stability-Runtime` at `19ea6967060166ba09db6cd4563bd87bd6b3d196`.

The URL fields are an observed mismatch with the README's NCP repository identity. This note does not change the NCP repository. Version `0.1.0` does not identify which commit this file came from.

## Local service boundary

The uploaded compose file builds a local image `ciw-backend:local`, runs `ciw serve --bind 0.0.0.0 --resume`, and publishes the port only on `127.0.0.1`. The container filesystem is read-only, all capabilities are dropped, and `no-new-privileges` is set. That matches the README's statement that the default service example is local and is not a remote or multi-user deployment. This session did not build or start the container.

## Technical reference

The uploaded technical reference is titled Notations Engineering Terminal. The NCP README says that file preserves earlier material and that operation-specific guides own later additions. Its quickstart is `python -m pip install -e .` and `python -m ciw demo`, which is a different entry sequence from the NCP README's `net doctor` / `net catalog` / `net start` sequence. Both sequences are documented in the supplied files. Neither was executed.

The technical reference lists next gates as acceptance requirements and says they are not gates claimed passed by that document. Interactive simulation around Blender, Godot, and Bevy is described there as a target. The same file says an existing Godot inspector is not general game-runtime control, and that a suspended-payload mechanic is a proposed case, not an additional runnable quickstart.

## Checks run on 8 October 2026

Python 3.12.3 on Linux parsed the uploaded `pyproject.toml` with the standard-library TOML reader.

| Check | Result |
| --- | --- |
| Project name and version | `computational-instrumentation-workbench` `0.1.0` |
| Console scripts | `ciw` → `ciw.cli:main`; `net` → `ciw.net:main`. No `ncp` script |
| Core dependencies | `numpy==2.4.3`, `websockets==16.0` |
| Documentation URL path `docs/quickstart.md` in this hub | Absent. This repository has no `src/` tree either |
| Compose publish address | `127.0.0.1` is present. Command array is `ciw`, `serve`, `--bind`, `0.0.0.0`, `--resume`, `--output-dir`, `/data` |
| Compose confinement | `read_only: true`, `cap_drop: ALL`, `no-new-privileges:true` are present |

Core pins were installed in a fresh virtual environment and imported:

```text
python 3.12.3
platform Linux-6.12.94+-x86_64-with-glibc2.39
numpy 2.4.3
websockets 16.0
```

That install is the two declared core dependencies only. It is not an installation of NCP, and it does not create the `net` or `ciw` commands.

## Not run

- Clone of `atomtrapping/Notations-Control-Protocol`. A repeat of `gh repo clone` during this check still returned repository not found.
- `python -m pip install .`, `net doctor --profile core`, `net catalog`, and `net start`.
- `python -m pytest -q` and `python -m compileall -q src`. The `src/` tree was not in the upload.
- The optional `plsr` extra and its git pin.
- The compose service.
- Any comparison of these bytes with commit `03740766…`, `26ffb9c…`, or `751d25cd…`.

When a session can read the repository, check these six hashes against a named commit before treating the upload as that commit. The core dependency pins above are already known to import on Python 3.12.3 for this Linux platform. The next command after a real checkout is the README quickstart, using a new output directory and retaining whatever `results/first-use-001/readiness.json` actually contains.
