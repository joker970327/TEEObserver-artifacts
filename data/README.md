# Measurement data

This folder contains the measurement data of the paper "TEEObserver: A Remote Attestation Scheme for ARM Secure World Based on Secure Virtualization".

| CSV | Figure / table | Contents | Rows |
|---|---|---|---|
| `fig06.csv` | Figure 6(a) | target hash time per request (4 targets × 3 configurations × 31 requests) | 372 |
| `fig06b.csv` | Figure 6(b) | initialization measurement time (3 configurations × K = 2, 4, 6) | 9 |
| `fig07.csv` | Figure 7 | individual requests: latency, its three phases and the queueing time | 16,200 |
| `fig08.csv` | Figure 8 | Massif heap and stack snapshots, Raspberry Pi 3B | 187 |
| `table08.csv` | Table 8, first three columns | individual requests: measurement, AK certification, report signing | 558 |

## Coverage

The following table lists which results of the paper can be reconstructed from the records in this folder and which are available only as aggregates.

| Result | Records in this folder | Aggregates only |
|---|---|---|
| Figure 6(a) | `fig06.csv`, one row per request | |
| Figure 6(b) | `fig06b.csv`, the nine plotted values | |
| Figure 7 | `fig07.csv`, one row per request | |
| Figure 8 | `fig08.csv`, one row per Massif snapshot | |
| Table 8: Measurement, AK certification, Report signing | `table08.csv`, one row per request | |
| Table 8: AK cert. verification, Report verification, Total | | mean and standard deviation in the paper |
| Table 9: TEEObserver row | | derived from the Table 8 means |

The last three columns of Table 8 are reported by the benchmark of the Normal World application (TOP).
It computes the mean and standard deviation over the 30 requests of each target but does not record the individual requests.
Total is the end-to-end time measured for each request.
Its standard deviation was computed from the per-request totals, so it cannot be reconstructed by adding the statistics of the phases.

## Notes

Times are in ms, memory in KiB and sizes in bytes. The unit of each column is given in its name.
In `fig06.csv` and `table08.csv`, `run 1` is the discarded warm-up request (`warmup=1`), and the means use runs 2–31.
In `fig06b.csv`, each value is the time the SPM spends measuring all partitions at boot, from one boot per configuration and K. TOA is part of every deployment and is not listed in `target_partitions`.
In `fig07.csv`, target `0x8003` is OP-TEE OS (11 MiB).
The OP-TEE OS targets are named after the memory that the SPM manifest reserves for them. The three instances run the same image, so their measured ranges are identical.

The measurement setup is described in Section 6 of the paper and in [`docs/`](../docs/).
