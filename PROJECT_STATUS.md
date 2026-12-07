# llm-d contribution status

Observed December 7, 2026 UTC. PR #1662 was refreshed at 17:47 UTC; other entries retain the earlier snapshot observations.

| Contribution | Head | Verified status |
| --- | --- | --- |
| [Router #3965](https://github.com/llm-d/llm-d-router/pull/3965) | `023f9c52381cd12e54d82cfc5e998a5272861f2a` | Open; 44 successful check runs, 13 skipped, License status successful; maintainer review pending. |
| [Router #5027](https://github.com/llm-d/llm-d-router/pull/5027) | `b5f31bf2575be696b082a9ceadfe158cc361e2b0` | Open; 42 successful check runs, 11 skipped, License status successful; maintainer review pending. |
| [Autoscaling Draft #1641](https://github.com/llm-d/llm-d-autoscaling/pull/1641) | `7f390ed097dc23fd800a4da2a1659a2e7c6f35fd` | DCO and signature checks passed; benchmark workflows require maintainer approval. |
| [Autoscaling Draft #1662](https://github.com/llm-d/llm-d-autoscaling/pull/1662) | `0e6c8a6d6520fc7729286d2b0c33187b9bcbb15c` | DCO and signature checks passed; benchmark workflows require maintainer approval. |

All four heads have GitHub-verified signatures and merge cleanly against the
observed upstream bases: Router `d5d37fdec46fa91912220f2bdd772ba1ff9c6045` and
Autoscaling `67a6fde895aedf66131868eec779b800e4b92773`. No submitted review or
inline finding was present in the audit. An `action_required` workflow with zero
jobs is not a successful validation run. 
The [#3110 progress update](https://github.com/llm-d/llm-d-router/issues/3110#issuecomment-7487216186)
links #5027 and its observational scope. The
[#1595 progress update](https://github.com/llm-d/llm-d-autoscaling/issues/1595#issuecomment-7487217736)
links Draft #1662 and identifies the remaining official evaluation requirements.

## Capacity Ledger

#5027 records supported requested sequence fanout through teardown and exposes
it separately from the timestamped engine-running sample. It changes no routing
or admission decisions. Its recorded signed-head presubmit, producer/P2P race,
focused EPP integration, network exchange and allocation evidence are historical
local results; the status refresh did not rerun them.

Stage 2 is a separate local research patch based on current upstream. It reuses
scalar samples and takes explicit generation, engine/rank, booking coverage and
resolved-capacity provenance. Its value-only result must remain with that input
envelope. It adds no production caller, booking lifecycle, polling endpoint,
configuration flag, routing change or admission consumer.

The effective vLLM configured running-sequence ceiling is `max_num_active_seqs`
when set, otherwise `max_num_seqs`, per scheduler/rank. Stock vLLM at source pin
`3db01e548699eb6c81d808ad7f9fed6809bdb0a3` exports no scheduler-capacity metric
through its regular logger. The development-only server-info endpoint is not a
suitable required production source. A deployment-owned resolved configuration
record needs actual overrides and generation/rank proof; otherwise capacity is
unknown. A configured ceiling does not establish currently available capacity.

Booked demand can include queued work. Running scrapes omit paused streaming
input sessions that retain scheduler admission capacity. Scrape lag, bypass,
cancellation lag, separately completed choices and delayed peer state prevent
exact overlap attribution. Used remains unknown; neither the positive-addition
watermark formula nor `max(Booked, Scraped)` is a validated admission bound.

The exact research diff has a verified detached SSH signature and independent
review with no unresolved material findings. Focused tests compiled from the
actual helper and test files passed with race detection in the Linux arm64
builder and native Go 1.27.4 environment, including HTTP metrics extraction.
Three source mutations failed their intended assertions. Seven event-driven
synthetic traces cover 33 checkpoints. At the 13 post-receipt checkpoints,
watermark MAE was 28/13 slots and max MAE was 24/13; both error ranges were -6
through +4 slots. These are counterexamples, not production accuracy estimates.
The native Apple M4 helper benchmark measured 36.65-40.45 ns/op with zero
allocations; polling, publication and request lifecycle costs are excluded.

Formatting, module tidiness, ordinary lint, security lint, image-tag policy,
boilerplate, telemetry and review-playbook checks passed. Full
presubmit did not complete: the repository-wide vulnerability scan was stopped
after prolonged execution without a result. No vulnerability-scan pass or
finding is inferred. The full producer-package race attempt was also interrupted
during linking; the passing race results are focused file-list tests. No code
commit, feature-branch push or follow-up PR was created. The signed diff remains
a local research artifact pending full validation and production-contract work.

The patch stays local pending a maintainer-approved capacity-source, identity,
coverage and observation contract. Production integration would consume #5027's
booking contract after it lands. Dispatch accounting #4462, projected KV work
#4464 and bounded burst policy #4833 remain separate scopes.

## Autoscaling

#1662 compares KV-only, engine-running-only and router-in-flight-only policies
on one colocated pool without Coordinator or P/D. #1641 is a separate Coordinator
slot-guard experiment. The retained 1,957-trial public-substitute research,
including 1,584 held-out evaluations, is simulation evidence. At 120-second
startup in the sustained-overload cell, engine-running recorded 670 deadline
failures per 15,240 offers versus 697 for KV, with 3,009.375 versus 2,863.125 mean
simulated replica-seconds. The relative increase over KV is 5.108%.

The max_num_seqs follow-up audits the complete 1,957-trial archive and adds
762 unique simulations while reusing 384 trials. The matched 32/64/128-slot
comparison has 666 calibration and 480 held-out trials with eight paired
seeds. Capacity and scaling targets are distinct; actual reported KV geometry
remains 736,736 tokens per replica. At 120-second startup, shared-prefix
running-minus-KV SLO gaps are 18.02, 52.63 and 25.40 percentage points at
32, 64 and 128 slots. KV retains the cold-memory lead. At 128 slots all
three overload signals have zero failures per 15,240 offers and 71.92%
attainment; KV uses 2,902.5 mean sampled replica-seconds versus 2,968.125
for either count signal. The supplemental calibrated count-signal ordering
change at 32 slots is inconclusive. Independent raw-data, paired-interval and
published-source review found no unresolved blocking findings. The signed
results commit changes only six benchmark evidence and reproduction files and
merges cleanly with Autoscaling main `6134a9d124208777ea32a65d986d47e1e8efd620`.
The PR remains Draft; DCO and signature checks passed, while benchmark CI
requires maintainer approval. The [maintainer response](https://github.com/llm-d/llm-d-autoscaling/pull/1662#issuecomment-7490913357) links the
[capacity matrix and reproduction](https://github.com/htang7415/llm-d-autoscaling/blob/0e6c8a6d6520fc7729286d2b0c33187b9bcbb15c/benchmark/protocol/verdicts/optimized-baseline/single-pool-capacity.md).

Official live simulator Step 2, pinned BLIS Step 3 and GPU Step 5 remain pending.
The required pinned BLIS revision remains unavailable for validation. GPU work needs the effective engine
limits and run plan reviewed before scheduling. No GPU or production validation
is claimed. Autoscaling #1629/#1637 and llm-d/llm-d#3114 are merged;
llm-d/llm-d#3111 remains open. The
[benchmark packet](https://github.com/htang7415/llm-d-autoscaling/blob/0e6c8a6d6520fc7729286d2b0c33187b9bcbb15c/benchmark/protocol/verdicts/optimized-baseline/single-pool-signals.md)
contains frozen inputs and protocol limitations. Private evidence remains local.

## Next increments

- Establish the engine-capacity source and generation/rank coverage contract
  before production Slot integration or any admission consumer.
- Memory: validate a supported cache geometry and denominator, keeping logical
  demand distinct from physical allocation and coordinating with #4464.
- Step: identify per-iteration scheduled-token telemetry and its effective
  budget; running counts and a batching maximum do not establish occupancy.
- Complete official Autoscaling evaluation when the simulator and an approved
  GPU venue are available; respond to actionable maintainer findings.

Both repositories' private workflows contain the mandatory PR Submission Style
Gate. Upstream policies and templates are unchanged. No merge or GPU run was
performed.
