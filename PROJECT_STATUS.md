# llm-d contribution status

Snapshot for December 6, 2026 (America/Chicago).

| Repository | Upstream main | Fork main |
| --- | --- | --- |
| llm-d-router | `f87e896454acca385dae400aed7042803238f414` | `732c959b0090fbc0188a136d93f53a85e5236987` |
| llm-d-autoscaling | `67a6fde895aedf66131868eec779b800e4b92773` | `b3313cd5cdf7a4a526a6e682254387102cb4dbdc` |

## Active contributions

- **Router capacity ledger.** Local signed candidate `3caa152deccdf44c2108b809b8c023a7ce6eceff` passed producer and network P2P race suites. Full presubmit is pending. First implementation slice observes requested sequence slots on supported colocated placements through the existing in-flight lifecycle and replica sync. Cross-replica dispatch counts landed in #4462. KV growth projection in #4464 and bounded queue draining in #4833 remain separate. [#3110](https://github.com/llm-d/llm-d-router/issues/3110)
- **Single-pool autoscaling.** Draft PR #1662 at `65928947f4eb71f5ab31001acbd05f6d04a442ac` is submitted and mergeable. The signature is verified and DCO passed. The benchmark compares KV-only, engine-running-only and router-in-flight-only policies under a common topology. Independent audit regenerated the results for 1,957 substitute trials, including 1,584 held-out evaluations. At 120-second startup under sustained overload, engine-running saw 670 deadline failures per 15,240 offers against 697 for KV. The 4.860% symmetric cost gap uses the larger replica-time total as its denominator. The KV-relative cost increase is 5.108%. Official BLIS and live GPU validation are pending. [#1662](https://github.com/llm-d/llm-d-autoscaling/pull/1662)
- **Multi-role overflow guard.** Open and mergeable at `023f9c52381cd12e54d82cfc5e998a5272861f2a`. All required GitHub checks passed on this head, with 42 successful and 12 skipped in the PR rollup. Both commits have DCO and verified signatures. Maintainer review is pending. [#3965](https://github.com/llm-d/llm-d-router/pull/3965)
- **Coordinator slot-guard benchmark.** Separate open and mergeable draft at `7f390ed097dc23fd800a4da2a1659a2e7c6f35fd`. DCO and signature checks passed. The separate benchmark CI workflow requires approval. [#1641](https://github.com/llm-d/llm-d-autoscaling/pull/1641)

## Completed

- **Opt-in zero-score exploration.** Merged from `f7899838312553acf259bce85b1eeca32cc9bcae` as `e29448089e3dd44de8c569fbbf9f95a15795bd31` and released in router v1.1.0. [#3972](https://github.com/llm-d/llm-d-router/pull/3972)

## Next work

- Validate the single-pool benchmark under the official simulator protocol and on a matched live deployment when the required simulator and GPU environment are available.
- Revisit the router's SGLang prefill bootstrap follow-up when the room-only engine contract ships. The router wire tests already verify that port and room can be encoded without a host. [Router #4831](https://github.com/llm-d/llm-d-router/issues/4831) [SGLang #55704](https://github.com/sgl-project/sglang/pull/55704)
