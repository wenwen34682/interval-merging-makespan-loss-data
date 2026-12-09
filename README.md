# Makespan loss from interval merging in fixed-trajectory vehicle scheduling

The dataset includes parking trajectories recorded in Gazebo simulations, benchmark inputs, computed schedules, and continuous-clearance validation results.

[Data version used in the paper](https://github.com/wenwen34682/interval-merging-makespan-loss-data/tree/c9fd5bf65b5022b1ca5d62836b8ab2b9ef2958b2)

| Files | Paper results |
| --- | --- |
| [Parking trajectories](parking/trajectories/), [footprint](parking/footprint.json), [recorded departures and stops](parking/sequential_dispatch.csv) | Rectangular vehicle footprint in Figure 3(c), twelve-vehicle paths in Figure 4, and the recorded sequential run in Figure 7(a). |
| [Rotation inputs and validation](rotation/) | Two-vehicle in-place turn and translated control in the appendix. |
| [Schedules and ablations](schedules/), [continuous validation](validation/), [departure-time errors](schedules/start_errors/) | Figures 6–8 and Tables 1–4. The [nominal](schedules/start_errors/nominal_validation.json) and [error-constrained](schedules/start_errors/robust_validation.json) files contain pair-level validation summaries. |
| [Sampling results](sampling/), [critical differences and heading comparisons](sampling/critical_61.csv) | Figure 5, Table A.1 and the Appendix. Includes seven sampling settings, 61 critical differences and four heading comparisons per difference. |
| [Benchmark inputs](benchmark/inputs/), [64 configurations](benchmark/configurations.csv), [departures](benchmark/departures.csv), [32 matched comparisons](benchmark/matched_pairs.csv), [ladder intervals](benchmark/ladder_r1_r2_intervals.json) | Figure 9 and Table 5. The input folders contain the 16 instances and their parameters. |
| [Parking timings](sampling/timing_summary.csv), [benchmark timings](benchmark/timing_fields.csv), [benchmark stage scope](benchmark/timing_scope.json) | Computational cost. The parking totals for shared time-grid preparation and rotation projection are in `pivot_total_s`. Dispatch timings in `four_dispatch_calls_s` include prechecks. Benchmark optimizer times exclude model construction and prechecks. |

Positions are in metres and yaw is in radians unless stated otherwise in the header. Positions refer to `base_footprint`, where positive x points forward and positive y points left. R1 and robot1 identify the same vehicle, and so on.

In parking trajectories, `t_local_s` is measured from the vehicle's dispatch and `t_from_first_dispatch_s` from the fleet's first dispatch. The sequential dispatch table uses the fleet clock. Benchmark trajectory times are local to each vehicle's departure. The rotation inputs share a common zero at the start of the one-second example. Schedule times use the first scheduled departure as zero. The departure-time error files distinguish this planned zero from the first actual departure.

All seven sampling settings use a **0.02 s departure grid**. For an ordered pair i–j, a positive departure difference means j departs later than i. A signed tick is a departure difference in units of 0.02 s. The geometry time step (`dt_s` or `geometry_dt_s`), maximum arc-length step (`arc_m` or `max_arc_step_m`) and mask expansion (`layers`) describe the geometry settings. The four heading comparisons use the original nodes and three resampled profiles.

OPTIMAL describes a solver result. Model infeasibility means the model has no schedule. PASS means continuous verification met the criterion, FAIL indicates a violation and UNRESOLVED indicates an unfinished check. NOT_RUN or a blank verification field indicates that verification is unavailable or inapplicable. Sampled minima and certified lower bounds are separate quantities in metres. In the sampling table, `starts_s` is a JSON object keyed by vehicle. Validation files referenced by sampling and ablation rows are relative to the dataset root.

The benchmark `plan` fields come from a spreadsheet export. Numeric and Boolean values are stored as strings and should be converted explicitly when read.

Read the first recorded pose of R1 with Python from the dataset root.

~~~python
import csv

with open("parking/trajectories/R01.csv", newline="", encoding="utf-8") as stream:
    pose = next(csv.DictReader(stream))
print(float(pose["t_local_s"]), float(pose["x_m"]), float(pose["y_m"]), float(pose["yaw_rad"]))
~~~
