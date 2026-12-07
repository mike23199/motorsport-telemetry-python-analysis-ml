# 03 - Telemetry Analysis & Reporting

## 📌 Objective
Analyze cleaned motorcycle telemetry data (10,350 samples at 20 Hz across 5 laps) from Racing Circuit to compare lap performance, inspect speed, throttle, and brake behavior along lap distance, visualize cornering/acceleration distributions and track layout, and summarize clear, evidence-backed findings without overclaiming beyond the data.

## 🛠️ Methodology & Steps Performed
1. **Dataset Verification:** Confirmed cleaned telemetry dimensions (10,350 rows × 41 columns), zero missing values (`NaN`), constant `0.05s` time step (20 Hz), and lap metadata (5 laps, start/end times, and lap durations).
2. **Lap Delta & Summary Comparison:** Calculated each lap's time delta against the fastest lap (`delta_to_best`) and compiled per-lap metrics including sample count, maximum and mean `GPS Speed`, peak `Brake_pressure`, and share of time at high throttle (`TPS > 90%`).
3. **Distance-Aligned Multi-Lap Speed & Distribution Plots:** Plotted `GPS Speed` against `lap_distance` across all 5 laps, compared per-lap speed distributions with box plots, and plotted `InlineAcc` vs. `LateralAcc` to inspect combined longitudinal and lateral acceleration.
4. **Focused Lap Comparison (Lap 3 vs. Lap 5):** Stacked `GPS Speed`, `TPS`, and `Brake_pressure` over `lap_distance` with a shared horizontal axis to examine speed, throttle, and braking behavior at matching track positions.
5. **Speed-Colored Track Map & Reporting:** Plotted `GPS Longitude` against `GPS Latitude` colored by `GPS Speed` for Lap 5 and documented concise takeaways and an executive summary grounded in the observed data.

## 📊 Key Findings & Engineering Insights

### 1. Lap Pace & Throttle Share
* **Fastest vs. Slowest Lap:** Lap 5 set the fastest lap time at `99.736s` (`1:39.736`), while Lap 1 was slowest at `108.105s` (`+8.369s` behind Lap 5); Laps 2, 3, and 4 ranged from `+2.945s` to `+4.351s` behind Lap 5.
* **Speed & High Throttle:** Lap 5 recorded the highest mean `GPS Speed` (`111.56 km/h`), highest peak `GPS Speed` (`186.08 km/h`), highest median speed in the lap box plot, and the largest share of lap time above 90% `TPS` (`18.75%`).

### 2. Track Sections & Rider Inputs
* **Distance Alignment:** Comparing laps over `lap_distance` aligns the same circuit points across different lap times, showing similar full-throttle acceleration into the main braking zone (`~250–260 m`), a sharper low-speed drop on Lap 3 around `1,550–1,750 m` (`~53 km/h` vs. `~73–75 km/h` on Lap 5), and longer full-throttle stretches on Lap 5 in later sections (`~2,100–2,250 m`).
* **Scope of Evidence:** Combined `InlineAcc` vs. `LateralAcc` and the speed-colored track map provide general distribution and spatial context along the circuit, while conclusions on setup, braking calibration, and grip limits require multi-session data and further validation.

