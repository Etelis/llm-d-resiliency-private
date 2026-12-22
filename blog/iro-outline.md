# When a decode group fails, how much inference can llm-d preserve?

Working outline for the llm-d blog. Follow one production incident from the first interrupted
request to full recovery. Return to the same timeline after testing the llm-d Resiliency Operator (IRO).

## Opening

Lead with the duration of the interruption and the share of requests that missed their latency
targets. Give the reader a denominator and observation window. Preview the measured recovery time
from fault injection and the estimated share of historical downtime that IRO could have avoided.
Label each result **Observed**, **Measured in a test** or **Estimated**.

## 1. One decode group stops serving

Start with the first signal an operator saw. Sketch the path of a request through prefill and decode.
Show how many decode groups shared the traffic, how many GPUs each used and how busy they were.

- Which requests were already streaming when the group stopped? Which requests could move elsewhere?
- Did the surviving groups absorb the traffic? Check whether queues grew even if throughput held steady.
- When did the group return, and how long did it take to clear the backlog?

**Figure 1.** Align available groups, incoming request rate, output tokens per second, waiting requests,
time to first token (TTFT) and time per output token (TPOT) on one clock. Mark the fault, first successful
generation on the returning group and full recovery. Include p50 and p99 latency alongside failed and
aborted requests so the chart accounts for requests that never produced a token.

## 2. How much did failures cost across the deployment?

Zoom out to the observation period. Group related alerts into incidents. Separate planned maintenance
and count overlapping outages only once per affected group. Explain how logs confirm a root cause.
Keep unresolved cases visible. A lost engine process alone does not establish a GPU hardware fault.

**Figure 2.** Rank fault types by incident count and by unavailable group-minutes side by side.
Identify which faults account for the most lost capacity and use one of them for the recovery walkthrough.

## 3. Why does one failed member interrupt a whole group?

Use a small mixture-of-experts example to show which experts become unreachable when a rank dies.
Compare two placements of the same experts. In one, the survivors still cover every expert. In the
other, the engine must rebuild the group. Explain what a restart costs on the observed deployment.

**Figure 3.** Trace one token through both placements. Mark the surviving copy of the expert it needs.

## 4. How IRO brings a group back

Introduce IRO through [one member failure](../docs/failures/member-dies.md). Identify the evidence
the engine supplies, the decision IRO records and the Pod replacement that LeaderWorkerSet handles.
Show where the engine must support changing membership and how to verify generation after the change.

**Figure 4.** Follow a group from four members to three and back to four. Mark two times separately.
Service returns when the affected group completes a valid generation. Capacity returns when the
replacement joins and the full group serves again. Track fleet latency until it also recovers.

## 5. Which faults change the recovery path?

Use the [failure catalog](../docs/failures/index.md) to explain the decisions that differ from the walkthrough.

| Evidence | Recovery path to illustrate |
| --- | --- |
| Members pause and recover without a confirmed loss | Resume with the original membership. |
| Several members are confirmed dead | Check whether the engine can reconfigure with the survivors. |
| A Pod disappears | Identify every member lost with that Pod and assess the remaining group. |
| A member stops responding | Explain why a timeout alone cannot authorize removal and when policy escalates. |
| A replacement cannot join | Show the capacity policy for continuing below full size or rebuilding. |
| Reconfiguration fails or generation cannot be verified | Show the fallback to group reconstruction. |

Include one short example of a lost reply during recovery. Explain what a new controller leader
can establish from the journal and what it must confirm with the engine before acting again.

## 6. What changes under the same load?

Compare the deployment's usual recovery policy with IRO. Replay the same workload at steady state,
inject the same fault and repeat each trial. Document the engine version, topology, redundant expert
placement, traffic mix, trial count and sampling interval. Identify simulated steps and manual commands.

- Measure healthy throughput and memory overhead with redundancy enabled.
- Vary the number of failed members and include a case that forces a full reset.
- Report interruption time, time to full capacity, throughput while reduced and variation across trials.
- Count successful requests meeting both TTFT and TPOT targets per second. Report the thresholds,
  failed streams and retries alongside this goodput measure.

**Figure 5.** Overlay both recovery paths using the same time origin and axes as Figure 1.
Show the effect on the surviving groups as well as the group under repair.

## 7. What could we have saved?

Return to the opening incident. Match it to a tested fault, topology and load. Draw the estimated
recovery path as a dashed line over the observed trace. Explain which requests were already lost
before detection and how much spare capacity the other groups had.

Apply the same criteria across the incident set. Report eligible, ineligible and unknown counts
with the total as denominator. Give unknowns zero credit in the conservative estimate.

**Figure 6.** Show the range of recoverable group-minutes, useful tokens and equivalent compute value.
Integrate the difference between measured baseline and estimated IRO serving capacity over time,
weighting reduced operation by its measured throughput fraction. Convert full-group hours to equivalent
GPU-hours using group size. Cap additional useful work by actual demand and account for queued work
that eventually completed.

Show one worked calculation using a stated GPU-hour rate. Deduct incremental redundancy and standby
costs over the entire period. Report a range across recovery times and traffic assumptions.
Call out any billing changes separately. A fixed fleet can serve more requests at the same spend.

## 8. What operators can try today

Summarize the tested configurations and unresolved limits. Link to the
[fault injection plan](../docs/fault-injection-test-plan.md) and invite readers to contribute
failure traces or reproduce a scenario on their own topology.

## Editorial references

- [llm-d production measurements](https://llm-d.ai/blog/running-llm-d-in-production) for the serving context.
- [Dynamo recovery](https://developer.nvidia.com/blog/?p=121821) for the impact on surviving workers.
- [SGLang Elastic EP](https://www.lmsys.org/blog/2026-03-25-eep-partial-failure-tolerance/)
  for measuring throughput after losing ranks.
- [vLLM Elastic EP](https://vllm.ai/blog/2026-05-14-elastic-expert-parallelism) for runtime membership changes.
- [Production incident study](https://arxiv.org/abs/2511.07424) for classifying faults.
- [HyperPod cost analysis][cost]
  for making pricing assumptions explicit.

[cost]: https://aws.amazon.com/blogs/machine-learning/reduce-ml-training-costs-with-amazon-sagemaker-hyperpod/
