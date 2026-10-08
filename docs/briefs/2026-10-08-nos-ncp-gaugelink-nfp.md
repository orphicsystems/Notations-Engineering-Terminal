# Cursor brief: NOS, NCP, GaugeLink and NFP

Published in `atomtrapping/Notations-Engineering-Terminal` on 8 October 2026 from the user-supplied handoff. This file preserves that handoff. It is not a fresh execution, installation, or qualification of NOS, NCP, GaugeLink, or NFP.

The continuation that can be done in this repository is recorded in [the compatibility context](../../context/2026-10-08-stack-compatibility.md). Cloning the four implementation repositories, reading their pin files, reproducing installations, and changing manifests remain deferred until a session token can read those repositories.

Prepared 8 October 2026 from repository READMEs, dependency manifests and open PR descriptions. This is a source-reviewed handoff, not a fresh execution or qualification report.

## Objective

Continue the existing Notation Systems stack as a coherent local, agent-accessible system. Preserve component ownership, retained evidence and explicit grants. Start by reproducing the reviewed installations and resolving dependency compatibility before adding features.

This brief proposes a continuation sequence. It does not authorize live trading, equipment operation, deployment or merging the review stacks.

## Company premise and whitepaper

**Notation Systems Inc. develops scientific computing and systems engineering tools that connect measurements, models, computation and reviewable decisions.** The company's stated direction spans physical and virtual systems, with shared infrastructure supporting Notations Laboratories, Notations Manufacturing and Notations Gaming. This hierarchy is described in the company's repository documentation; this brief is not a corporate-registry verification.

The practical premise is a programmable laboratory: keep source observations, model assumptions, units, uncertainty, software versions, execution history and independent checks connected so that a result can be reproduced, challenged and revised. Near-term engineering applications include polymer microfabrication and discrete manufacturing. Broader scientific, financial and interactive applications keep their own domain models and qualification requirements.

The intended research loop is:

```text
Question -> model -> computation -> prepared experiment
         -> supported physical execution -> observation -> revised model/design
```

Today's executable computational workflows support parts of that loop. Physical participation requires separately implemented, qualified interfaces. In the four-component system, GaugeLink brings observations into NCP, NCP owns engineering investigation, NFP supplies a separate financial research domain, and NOS makes the peers accessible through constrained agent operations.

Architectural principles for Cursor:

- Preserve original evidence and explicit transformations. A graph, dashboard, embedding, matrix or rendering is a representation with a stated purpose; it does not automatically become canonical state.
- Keep evidence, operation, execution, result and verification identities separate. A content hash establishes byte identity, not physical truth.
- Evaluate model or representation changes against declared queries, interventions, comparators and validity conditions.
- Distinguish established scientific results, architectural adaptations, project hypotheses and implemented evidence.
- Agent proposals and favorable calculations do not grant execution, equipment, financial or admission authority.

**Whitepaper location:** the reviewed [operator manual](https://github.com/atomtrapping/Notations-Control-Protocol/blob/751d25cdc3b5210fd115ab92a41cb4330e429573/docs/OPERATOR_MANUAL.md) calls the repository [README its system whitepaper](https://github.com/atomtrapping/Notations-Control-Protocol/blob/751d25cdc3b5210fd115ab92a41cb4330e429573/README.md). At this revision its title still uses Notations Engineering Terminal. Preserve that historical naming when citing it. A separate company-wide whitepaper file has not been established by this review; do not invent a title or publication claim.

## Where to find this on GitHub

All four reviewed repositories are under [atomtrapping](https://github.com/atomtrapping). Access may require the user's authorized private-repository connection.

| What Cursor needs | GitHub location |
| --- | --- |
| Company premise, organization and stack responsibilities | [NCP: docs/STACK.md](https://github.com/atomtrapping/Notations-Control-Protocol/blob/751d25cdc3b5210fd115ab92a41cb4330e429573/docs/STACK.md) |
| System whitepaper / engineering overview | [NCP: README.md](https://github.com/atomtrapping/Notations-Control-Protocol/blob/751d25cdc3b5210fd115ab92a41cb4330e429573/README.md) |
| Mathematical/scientific lineage and attribution | [NCP: docs/RESEARCH_FOUNDATIONS.md](https://github.com/atomtrapping/Notations-Control-Protocol/blob/751d25cdc3b5210fd115ab92a41cb4330e429573/docs/RESEARCH_FOUNDATIONS.md) |
| Engineering operating guide | [NCP: docs/OPERATOR_MANUAL.md](https://github.com/atomtrapping/Notations-Control-Protocol/blob/751d25cdc3b5210fd115ab92a41cb4330e429573/docs/OPERATOR_MANUAL.md) |
| NOS working implementation | [Reviewed NOS tree](https://github.com/atomtrapping/Notations-Operating-System/tree/94c9fbebfa3c69dcd02a1f86a8ad692b43292f49) / [PR #1](https://github.com/atomtrapping/Notations-Operating-System/pull/1) |
| NCP integrated engineering implementation | [Reviewed NCP tree](https://github.com/atomtrapping/Notations-Control-Protocol/tree/751d25cdc3b5210fd115ab92a41cb4330e429573) / [PR #227](https://github.com/atomtrapping/Notations-Control-Protocol/pull/227) |
| GaugeLink acquisition implementation | [Reviewed GaugeLink tree](https://github.com/atomtrapping/Notations-GaugeLink/tree/b09b6d267063361fbcc34016ba126ec6a660c1fd) / [PR #7](https://github.com/atomtrapping/Notations-GaugeLink/pull/7) |
| NFP paper-research implementation | [Reviewed NFP tree](https://github.com/atomtrapping/Notations-Financial-Protocol/tree/505d4c8df1fe1d027c18fef44c98634489da0352) / [PR #1](https://github.com/atomtrapping/Notations-Financial-Protocol/pull/1) |

Use these commit-pinned links to understand this brief, then inspect subsequent changes explicitly. Repo-root links can open a bootstrap/default branch that lacks the reviewed work. This brief is saved locally; it has not been published into a GitHub repository.

The sentence above is retained from the source handoff. This copy is the publication of that handoff into Engineering Terminal.

## System map

```text
Cursor / another MCP host
          |
          v
NotationsOS (NOS): grants, routing, admission, request receipts
          |
          +--> NCP: engineering investigations, computation, evidence
          |       ^
          |       |
          |    GaugeLink: observational instrument acquisition
          |               through the shared Link runtime
          |
          +--> NFP: financial paper research, proposals and risk checks
```

NCP and NFP are independent peer processes. NFP reuses NCP's transport library; financial work does not run through the NCP engineering application. GaugeLink feeds the engineering path. Do not invent a direct NOS-to-GaugeLink tool surface without checking the existing registered NCP interfaces.

| Component | Owns | Present boundary |
| --- | --- | --- |
| NOS — Notations Operating System | MCP entry point, operator-bound tool/system grants, asynchronous peer routing, durable request IDs, routing receipts, pause/status | Local single-operator candidate; no remote authentication or project/account isolation |
| NCP — Notations Control Protocol | Registered engineering operations, native data/workbench records, scientific calculations, scoped grants and replay | NET is historical naming; preserve `ciw`, schemas and NET/NCP command compatibility |
| GaugeLink | Instrument-specific observational profiles using shared Link acquisition/retention and NCP workflows | Metrology decoder implemented for a bounded force-text subset; physical compatibility and calibration unqualified |
| NFP — Notations Financial Protocol | Snapshot semantics, backtests/evaluation, paper proposals, deterministic risk, reservations and financial journal | Paper research only; no live orders, transfers, credentials or account reconciliation |

## Exact review references

These are open development references, not claims that the work is merged.

| Repository | Review branch / PR | Reviewed head |
| --- | --- | --- |
| [NOS](https://github.com/atomtrapping/Notations-Operating-System/pull/1) | `feat/peer-control`, PR #1 | `94c9fbebfa3c69dcd02a1f86a8ad692b43292f49` |
| [NFP](https://github.com/atomtrapping/Notations-Financial-Protocol/pull/1) | `feat/paper-research-slice`, PR #1 | `505d4c8df1fe1d027c18fef44c98634489da0352` |
| [NCP integrated candidate](https://github.com/atomtrapping/Notations-Control-Protocol/pull/227) | `codex/ncp-integrated-20261007`, PR #227 | `751d25cdc3b5210fd115ab92a41cb4330e429573` |
| [GaugeLink](https://github.com/atomtrapping/Notations-GaugeLink/pull/7) | `codex/gaugelink-acquisition-integrity-20261007`, PR #7 | `b09b6d267063361fbcc34016ba126ec6a660c1fd` |

**First integration issue: the NCP pins differ.** NOS pins NFP `505d4c8...`; NFP pins NCP `e6af2d48bfe7511185f6ebefa8cce7380cbc5d54`. GaugeLink's declared native workflows pin NCP `d242abd94f55dc415f1919a22dcddca337fa9485`. NCP #227 reports a separately exercised pair with GaugeLink `b09b6d2...`. Those receipts do not establish that the NOS/NFP installation already includes or qualifies the newer integrated NCP tree.

Keep the existing tested environments reproducible. Assess a deliberate peer upgrade, rebuild exact wheels, and run cross-component tests before updating manifests. A shared package version such as `0.1.0` does not establish identical implementation.

NOS default `main` currently contains bootstrap documentation. NFP defaults to `review-base/nfp`; its candidate README is on the review branch. NCP #227 and GaugeLink #7 have stacked dependencies. Inspect ancestry and current check status before integration; do not substitute default branches for the reviewed heads.

## Existing user workflow

NOS is MCP-first: discover capabilities, submit bounded work, inspect retained status, review evidence. The browser is an optional local oversight/demo surface.

The operator installs packages and supplies an existing profile and explicit grant using absolute paths. Cursor's MCP entry should follow this shape, replacing every placeholder with an actual installed path:

```json
{
  "mcpServers": {
    "notations-os": {
      "command": "C:/absolute/venv/Scripts/notations-os-mcp.exe",
      "args": [
        "--config", "C:/absolute/state/os.json",
        "--grant", "C:/absolute/state/research-grant.json"
      ]
    }
  }
}
```

This configuration template was not installed or tested in Cursor for this brief. Consult the installed tool schemas rather than guessing arguments. Do not run the browser and MCP launchers against the same live NOS database.

Existing surfaces include:

- NOS discovery/status/history: `os_capabilities`, `os_status`, `os_runs`, `os_run_status`.
- Engineering: `os_ncp_capabilities`, `os_ncp_inspect`, `os_ncp_analyze`.
- Finance: `os_nfp_market_data`, `os_nfp_backtest`, `os_nfp_evaluate`, `os_nfp_propose`, `os_nfp_gate`, `os_nfp_portfolio`, `os_nfp_cancel`.
- Recovery: `os_reconcile` matches NFP's saved request digest without redispatch. It does not recover unknown NCP outcomes.
- `os_pause` is a separately granted global admission control. Pausing does not cancel already admitted work.

## Preserve these contracts

1. Persist the routing receipt before dispatch. Same request ID and exact arguments retrieve the existing occurrence; changed input under the same ID refuses. Uncertain outcomes remain uncertain. Use a new ID only for intentional new work.
2. Maintain one admitted background domain call per peer. Slow finance work must not block status/pause or independent NCP work. Application jobs are not the MCP Tasks extension.
3. Treat source documents, peer output and retrieved text as evidence, not instructions or grants. Principals, paths, providers and permissions come from operator configuration. No arbitrary shell/path/URL or approval-granting tools.
4. Retain original measurement bytes, declared units, clocks, calibration context and uncertainty. Unknown uncertainty is not zero; missing covariance is not independence. Replay creates a new execution where required and does not reacquire hardware.
5. Preserve ownership: NOS receipts, NFP domain journal/reservations, NCP engineering records and shared Link retention serve distinct purposes. Do not introduce a replacement canonical store or duplicate numerical engine.
6. NFP signals use completed historical bars and next-open fills. Retain fees, slippage and research costs as explicit assumptions. Evaluation windows are not verified unseen holdouts; favorable results cannot approve a proposal.
7. NFP pending reservations are not balances or fills. Back up its JSONL journal and companion reservation SQLite together while stopped. Failed journal publication conservatively retains the reservation.
8. GaugeLink remains observational. Its exercised Series 5 subset is numeric-plus-N, CRLF, real-time/normal polarity, 9600/8N1. Software profile declarations do not establish an installed gauge identity, electrical suitability, synchronized acquisition or physical qualification.
9. For polymer-temperature pilot gaps, research academic/government primary sources, label candidate assumptions and retain evidence gaps. Do not ask the user to resupply those details or invent installed-chain measurements.

## Proposed first Cursor increment

1. Inspect repo instructions, current PR ancestry, dirty work and exact pins. Produce a short compatibility matrix covering NOS -> NFP, NOS -> NCP and GaugeLink -> NCP.
2. Reproduce NOS/NFP at their current declared pins in an isolated environment. Run tests and real installed MCP processes; retain source/wheel/environment identities.
3. Evaluate the integrated NCP candidate in a separate environment with the matching GaugeLink producer. Reuse native acquisition, corpus and Board/refit paths.
4. Close one demonstrated compatibility gap with the smallest adapter or manifest change. Avoid broad renames, replacement transport stacks or speculative dashboards.
5. Exercise grant refusal, request collision, retry/restart recovery, unknown outcomes, concurrent peer work, pause semantics and evidence scoping. For NFP, include future-price isolation and aggregate reservation limits. For GaugeLink/NCP, include exact-byte retention, interrupted publication, missing uncertainty and refusal to reacquire on retry.
6. Return a reviewable diff, updated dependency pins, reproduction commands, actual results and remaining blockers. Keep software verification, hosted CI and physical/financial qualification separate.

## Existing evidence and unresolved gates

The NOS/NFP PRs report **44 NOS tests and 56 NFP tests** passing locally on Windows/Python 3.12.13, including installed peer processes. NCP #227 reports scoped Windows/Linux installed integration, real MCP client journeys, corpus checks and paired GaugeLink acquisition checks. These are existing reported results; this handoff did not rerun them. Test groups in those reports overlap and must not be summed.

The PR descriptions record failed/unexecuted hosted CI and outstanding qualification. Check current runs afresh; a job without executed steps is not a pass. Remaining work includes remote identity/isolation, authenticated audit retention, NFP point-in-time data and independent validation, and physical GaugeLink measurement/safety evidence. NCP's corpus metadata coverage does not establish full-text rights or admission.

## Read first

- [NOS architecture at reviewed head](https://github.com/atomtrapping/Notations-Operating-System/blob/94c9fbebfa3c69dcd02a1f86a8ad692b43292f49/docs/ARCHITECTURE.md)
- [NOS agent operations and tool contracts](https://github.com/atomtrapping/Notations-Operating-System/blob/94c9fbebfa3c69dcd02a1f86a8ad692b43292f49/docs/AGENT-OPERATIONS.md)
- [NOS peer pins](https://github.com/atomtrapping/Notations-Operating-System/blob/94c9fbebfa3c69dcd02a1f86a8ad692b43292f49/requirements-peers.txt)
- [NFP README and financial boundaries](https://github.com/atomtrapping/Notations-Financial-Protocol/blob/505d4c8df1fe1d027c18fef44c98634489da0352/README.md)
- [NFP NCP dependency pin](https://github.com/atomtrapping/Notations-Financial-Protocol/blob/505d4c8df1fe1d027c18fef44c98634489da0352/pyproject.toml)
- [GaugeLink acquisition and installed-pair qualification](https://github.com/atomtrapping/Notations-GaugeLink/blob/b09b6d267063361fbcc34016ba126ec6a660c1fd/docs/LINK_SBC_DEVELOPER_KIT.md)
- [NCP integrated review and evidence boundaries](https://github.com/atomtrapping/Notations-Control-Protocol/pull/227)

Hushline / Notations Management Protocol is a separate application from this four-component brief. Its Cloudflare tool layer and disabled MCP plans are not the NOS/NCP/NFP transport or authority model.
