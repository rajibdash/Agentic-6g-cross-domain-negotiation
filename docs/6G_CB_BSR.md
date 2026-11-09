# Concept: Contention-Based Buffer Status Reporting for 6G

This note captures a conceptual approach for reducing reliance on dedicated PUCCH Scheduling Requests (SRs) when a UE has uplink data to report. It is an exploratory design, not a standardized 6G procedure.

## Proposed flow

```text
UE                                                gNB
 |                                                  |
 |========== Data arrives in buffer ===============|
 |                                                  |
 |-- CB-BSR MAC CE over shared / contention PUSCH -->|  Asynchronous report
 |                                                  |  ML-assisted scheduler
 |<-- Dynamic or configured uplink grant ------------|
 |-- Uplink data on PUSCH -------------------------->|
```

The UE reports its buffer status on a contention-based shared uplink resource. The gNB can combine the report with predicted traffic to allocate a proactive grant.

## Illustrative scheduler logic

```python
def process_incoming_cb_bsr(ue_id, mac_ce_payload):
    lcg_id = mac_ce_payload.get("lcg_id")
    reported_buffer = mac_ce_payload.get("buffer_size")
    prediction_active = mac_ce_payload.get("prediction_flag")

    allocated_resources = calculate_prbs(reported_buffer)

    if prediction_active:
        arrival_rate = mac_ce_payload.get("traffic_periodicity")
        predicted_burst_increment = gnb_traffic_predictor_inference(
            ue_id, lcg_id, arrival_rate
        )
        allocated_resources += calculate_prbs(predicted_burst_increment)

    return allocate_uplink_grant(ue_id, allocated_resources)
```

The function names above are illustrative placeholders. A practical study should define the MAC CE format, contention-resource configuration, collision handling, prediction inputs, scheduling policy, and fallback behavior.

## Open design questions

- How should UEs select shared resources and avoid repeated collisions?
- How should the gNB distinguish and validate simultaneous reports?
- What fairness and overload controls prevent proactive grants from wasting capacity?
- How should prediction uncertainty influence the size or timing of a grant?
- What reliability and latency targets justify using the contention path?

## Reliability safeguards to evaluate

- **Collision handling:** on a failed shared-channel transmission, the UE could use a bounded backoff policy. Evaluate collision probability and latency under load.
- **Fallback:** after a configured number of unsuccessful attempts, the UE could use a dedicated SR on PUCCH, where available.
- **Scheduling guardrails:** cap prediction-based allocation and prioritize reported buffer demand and service requirements.

These safeguards are research options; their parameters and standards compatibility require study.
