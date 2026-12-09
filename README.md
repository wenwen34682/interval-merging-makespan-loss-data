# Makespan loss from interval merging in fixed-trajectory vehicle scheduling

This dataset accompanies the manuscript of the same title. It contains 12 vehicle trajectories recorded in Gazebo parking simulations, generated benchmark inputs, computed schedules, and continuous-clearance validation results.

## Download

Download [fixed_trajectory_scheduling_data.tar.xz](./fixed_trajectory_scheduling_data.tar.xz?raw=true) and extract it with `tar -xf fixed_trajectory_scheduling_data.tar.xz`. The archive contains 243 data files and a README. Its SHA-256 is `fc28f63c47de387ea5f0617aa2510d6dac3d28bf269f51dde5b2834374d10f52`.

| Directory | Contents and manuscript references |
| --- | --- |
| `parking/` | Recorded trajectories, vehicle footprint (Figure 3(c)), twelve-vehicle trajectories (Figure 4), and the recorded sequential run (Figure 7(a)). |
| `rotation/` | Two-vehicle in-place rotation example and translated control in the Appendix. |
| `schedules/` and `validation/` | Baseline schedules, ablations, departure-time error cases, and clearance certificates (Figures 6–8 and Tables 1–4). |
| `sampling/` | Seven sampling settings, 61 critical pair–criterion–tick triples, continuous checks, and parking computation timings (Figure 5 and Table A.1). |
| `benchmark/` | 16 benchmark inputs, 64 configurations, 32 matched comparisons, and computation timings (Figure 9 and Table 5). |

Positions and clearances are in metres, angles are in radians, and times are in seconds unless otherwise marked. The vehicle frame is `base_footprint`, with positive x forward and positive y to the left. The departure grid is 0.02 s. For an ordered pair i–j, a positive departure difference means that j starts later than i.

The README inside the archive documents the data files, columns, and time origins. Figure references in both READMEs follow the manuscript after the figure merge.
