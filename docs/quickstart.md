# NCP local evaluation

Run these commands from a Notations Control Protocol checkout. Python 3.11 or newer. This hub does not contain that package.

The procedure is the local-evaluation section of the NCP README supplied on 8 October 2026. That README names `main` baseline `0374076695475669188d61698e4656ced2263e01`. The supplied package metadata installs `net` and `ciw`, and depends on `numpy==2.4.3` and `websockets==16.0`.

On 8 October 2026 those two pins imported on Python 3.12.3, Linux x86_64. The NCP package was not installed in that check.

## Core

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install .

net doctor --profile core
net catalog
net start --output-dir results/first-use-001
```

`doctor` checks installed package and dependency metadata. `catalog` lists command surfaces and provider requirements without executing them. `start` runs bounded synthetic oscillator, thermal-observer, and atmospheric workflows, including retained inspection and a thermal replay.

Read `results/first-use-001/readiness.json` for the checks and output locations. Use a new output directory for each run. Keep installation failures and dependency mismatches. A passing first-use receipt covers that installation and those checks.

## Workbench

```sh
net workbench --output-dir results/workbench
```

In a second terminal with the same environment:

```sh
ciw health
ciw send session.get
ciw send analysis.stats
ciw send result.list
ciw send workspace.save
```

`analysis.stats` creates a new result. Save before stopping the service. Restarting reopens saved state without rerunning its numerical operations. The default service binds to loopback.

## Polymer

```sh
net polymer demo --process injection_molding --output-dir results/polymer-demo-001
net polymer summary results/polymer-demo-001
net polymer verify results/polymer-demo-001 --output results/polymer-audit-001.json
net polymer replay results/polymer-demo-001 --output-dir results/polymer-replay-001 --summary
```

Review `results/polymer-demo-001/report/report.html`. The synthetic example includes a nonconforming dimension. A completed workflow and a passing arithmetic audit can sit next to a failed nominal tolerance comparison. The example is not a physical experiment or a part release.

## Earlier demo sequence

The supplied technical reference keeps an older entry sequence. Use it beside the core section above, not as a replacement. It installs the checkout in editable mode and drives `ciw` directly.

```sh
python -m pip install -e .
python -m ciw demo --output recordings/demo.json
python -m ciw analyze stats --recording recordings/demo.json --channel q --start 2 --end 8 --output-dir results/stats
python -m ciw analyze spectrum --recording recordings/demo.json --channel q --start 0 --end 12 --output-dir results/spectrum
python -m ciw inspect results/spectrum/workspace.json
```

The demo recording is a synthetic damped oscillator. The spectrum is a periodogram, not a spectrogram. Inspecting a workspace does not rerun the calculation.

Named outputs:

```text
recordings/demo.json
results/stats/workspace.json
results/spectrum/workspace.json
```

## Local service

From the supplied compose file, in an NCP checkout:

```sh
docker compose up --build
```

The service builds `ciw-backend:local` and runs `ciw serve --bind 0.0.0.0 --resume --output-dir /data`. The published port is `127.0.0.1` only, default `8765`. The container root is read-only, all capabilities are dropped, and `no-new-privileges` is set. The named volume `workspace` is mounted at `/data`.

This is the local workbench service. It is not a remote or multi-user deployment.

## Development checks

From the same technical reference, run these in the NCP checkout:

```sh
python -m pytest -q
python -m compileall -q src
git diff --check
```

`git diff --check` on this hub, before this section was added, reported no whitespace errors. `pytest` and `compileall` need the NCP `src` tree and tests.

## Next gates

The technical reference lists these as acceptance requirements for the current work. It does not mark them passed.

| Gate | Required demonstration |
| --- | --- |
| Compose | Bind a named model and its inputs. Check quantities, units, frames, clocks, representations, and dependencies before execution. |
| Execute and compare | Run registered providers and compare them with independent references under declared numerical policies. |
| Investigate | Retain baseline and candidate changes, assumptions, responses, uncertainty status, and checks, including invalid or unresolved cases. |
| Reopen and replay | Read saved records without executing providers. Replay creates a new execution identity and keeps the earlier history. |
| Challenge and recover | Reject altered bindings and incompatible inputs. Retain bounded failures and identify affected dependencies. |
| Inspect and hand off | Keep headless use working. Test each inspect client against retained `ciw.experiment-view.v1` records. |
| Physical apparatus | For each supported device, bind configuration and authorization. Test disconnects, duplicate requests, stale plans, and uncertain outcomes. |
| Qualify claims | Retain the evidence for each numerical, proof, or physical claim. Report startup, transfer, computation, and checking costs separately. |
| Interactive simulation slice | One small mechanic in one engine, then inspection, comparison, and explicit re-simulation. Add a second engine only after that path works. |
