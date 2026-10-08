# Stack compatibility, 8 October 2026

Curated working context for the NOS, NCP, GaugeLink, and NFP continuation. This note records what the [8 October handoff](../docs/briefs/2026-10-08-nos-ncp-gaugelink-nfp.md) states and what this Engineering Terminal session could check. It does not qualify software, hosted CI, physical measurement, or financial research.

Hub baseline at the start of this note: `atomtrapping/Notations-Engineering-Terminal` `main` `1ae14febf66ed194bca46ab950de53cd1e9438b5`.

## Session access

On 8 October 2026 the Cloud Agent token for this run was asked, through GitHub's installation-repositories API, which repositories it could see. The response `total_count` was 1:

- `atomtrapping/Notations-Engineering-Terminal` returned HTTP 200.

These returned HTTP 404 to both the API and `git ls-remote`:

- `atomtrapping/Notations-Operating-System`
- `atomtrapping/Notations-Financial-Protocol`
- `atomtrapping/Notations-Control-Protocol`
- `atomtrapping/Notations-GaugeLink`

The GitHub App configuration described in the user conversation was "All repositories." That setting and this run's issued token were not the same scope. No implementation tree was cloned. No pin file was opened. No wheel was built. No MCP process was started. The handoff's reported 44 NOS tests and 56 NFP tests were not rerun.

## Compatibility matrix

Pins below are copied from the handoff. They are not file reads of `requirements-peers.txt` or `pyproject.toml`.

| Edge | Pin stated in the handoff | Reviewed head stated in the handoff | Relationship |
| --- | --- | --- | --- |
| NOS → NFP | NOS pins NFP `505d4c8…` | NFP `505d4c8df1fe1d027c18fef44c98634489da0352` on `feat/paper-research-slice`, PR #1 | The stated prefix matches the reviewed NFP head. |
| NFP → NCP | NFP pins NCP `e6af2d48bfe7511185f6ebefa8cce7380cbc5d54` | Integrated NCP `751d25cdc3b5210fd115ab92a41cb4330e429573` on `codex/ncp-integrated-20261007`, PR #227 | Different commits. A shared package version such as `0.1.0` does not make them the same tree. |
| NOS → NCP | No NOS NCP commit is named in the handoff | Integrated NCP `751d25cdc3b5210fd115ab92a41cb4330e429573` | The handoff says the NOS/NFP installation is not established to include this newer tree. |
| GaugeLink → NCP | GaugeLink native workflows pin NCP `d242abd94f55dc415f1919a22dcddca337fa9485` | Integrated NCP `751d25cdc3b5210fd115ab92a41cb4330e429573` | Different commits. |
| NCP #227 → GaugeLink | The PR reports a pair exercised with GaugeLink `b09b6d2…` | GaugeLink `b09b6d267063361fbcc34016ba126ec6a660c1fd` on `codex/gaugelink-acquisition-integrity-20261007`, PR #7 | The stated prefix matches the reviewed GaugeLink head. That reported pair does not replace GaugeLink's own NCP pin. |

The named gap is the NCP commit split: NFP declares `e6af2d48bfe7511185f6ebefa8cce7380cbc5d54`, GaugeLink's native workflows declare `d242abd94f55dc415f1919a22dcddca337fa9485`, and the integrated candidate is `751d25cdc3b5210fd115ab92a41cb4330e429573`. NOS's own NCP pin remains unread.

Reviewed heads to check out, rather than default branches:

| Repository | Review ref | Head |
| --- | --- | --- |
| NOS | `feat/peer-control`, PR #1 | `94c9fbebfa3c69dcd02a1f86a8ad692b43292f49` |
| NFP | `feat/paper-research-slice`, PR #1 | `505d4c8df1fe1d027c18fef44c98634489da0352` |
| NCP | `codex/ncp-integrated-20261007`, PR #227 | `751d25cdc3b5210fd115ab92a41cb4330e429573` |
| GaugeLink | `codex/gaugelink-acquisition-integrity-20261007`, PR #7 | `b09b6d267063361fbcc34016ba126ec6a660c1fd` |

## Done in this repository

- The handoff is published at `docs/briefs/2026-10-08-nos-ncp-gaugelink-nfp.md`.
- The matrix and the deferred queue are published in this file.
- Engineering Terminal's own Markdown link check, from the environment setup on this hub, resolved 28 relative links at `1ae14febf66ed194bca46ab950de53cd1e9438b5`. That check does not cover the four implementation repositories.

## Deferred until a session can read the implementation repositories

These steps stay queued. They do not block publication of this note.

1. Open the reviewed heads above. Read NOS `requirements-peers.txt`, NFP `pyproject.toml`, and GaugeLink's declared native-workflow pin. Replace this matrix with file-backed commits, and record PR ancestry plus current check status.
2. Reproduce NOS and NFP at the declared pins in an isolated environment. Run their tests and installed MCP processes. Retain source, wheel, and environment identities.
3. Evaluate NCP `751d25cdc3b5210fd115ab92a41cb4330e429573` in a separate environment with GaugeLink `b09b6d267063361fbcc34016ba126ec6a660c1fd`. Reuse native acquisition, corpus, and Board/refit paths.
4. Close one demonstrated compatibility gap with the smallest adapter or manifest change.
5. Exercise grant refusal, request collision, retry/restart recovery, unknown outcomes, concurrent peer work, pause semantics, and evidence scoping. For NFP, include future-price isolation and aggregate reservation limits. For GaugeLink/NCP, include exact-byte retention, interrupted publication, missing uncertainty, and refusal to reacquire on retry.

Live trading, equipment operation, deployment, and merging the review stacks stay outside this continuation. Software verification, hosted CI, and physical or financial qualification stay separate claims.
