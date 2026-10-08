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
