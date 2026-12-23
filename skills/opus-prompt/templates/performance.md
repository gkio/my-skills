# Performance prompt pattern
Define the measured scope, peak vs cumulative, baseline workload, release configuration, output parity and target. Separate profiling from timed runs. Require repeated interleaved before/after trials, spread, noise, tradeoffs, and a negative result if warranted.

Example brief: Reduce peak RSS of the existing CLI on its largest repeatable local fixture by 50% without changing stdout, errors or exit codes. Verify the baseline first. Profile the dominant live allocation, vary one factor and remeasure ordinary builds under identical conditions. Report raw units, median, spread, CPU tradeoff and any shortfall.
