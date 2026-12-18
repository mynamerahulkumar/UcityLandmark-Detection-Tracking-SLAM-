# Seven-Point Rubric

Each criterion is scored from the executed notebooks and the `sense` checks. Pass means the implementation was run and the evidence below was observed.

| No. | Official Rubric Criterion | Implementation File | Evidence | Status |
|---|---|---|---|---|
| 1 | Implement the `sense` function for the robot class. | robot_class.py | `sense` adds `rand() * measurement_noise`, honors `measurement_range` and `measurement_range == -1`, and returns `[landmark_index, dx, dy]`. Direct checks passed, and Notebook 1 printed a non-empty measurement list that omitted the landmark outside range. | Pass |
| 2 | Initialize constraint matrices. | Notebook 3 | `initialize_constraints` builds zero `omega` and `xi` with shape `2 * (N + num_landmarks)`. The world center is written into `xi[0]` and `xi[1]` with strength 1. The heatmap cells executed for `N_test = 5`, 2 landmarks, `world_size = 10`. | Pass |
| 3 | Iterate through the generated `data` and update the constraints as you read in sensor measurement data. | Notebook 3 – slam() | Every measurement in `data[k][0]` updates `omega` and `xi` with weight `1/measurement_noise` between pose `k` and the landmark. | Pass |
| 4 | Update the constraint matrices as you read robot motion data. | Notebook 3 – slam() | Every `data[k][1]` motion updates `omega` and `xi` with weight `1/motion_noise` between pose `k` and pose `k + 1`. | Pass |
| 5 | `slam` returns a list of robot and landmark positions, `mu`. | Notebook 3 – slam() | `mu = np.linalg.solve(omega, xi)` with shape `(50, 1)` on the project run and both tests. Printed poses start at `[50.000, 50.000]` and are followed by 5 landmark positions. | Pass |
| 6 | Answer question about the final robot pose. | Notebook 3 | The answer cell uses the seeded run: true pose `[x=29.95038 y=65.49190]`, SLAM pose `[31.800, 66.005]`, distance 1.919, and explains motion noise, measurement noise, and the soft initial constraint. | Pass |
| 7 | `slam` passes all provided tests. | Notebook 3 | Both test calls were uncommented and executed. Output matches the original Udacity reference values for this `test_data` within 0.01 (max error 0.0032 and 0.0033). The comment block inside Notebook 3 differs by up to 0.3987 and 1.2881. See `docs/test_report.md`. | Pass |

Rubrics 3 and 4 are separate. Measurement updates and motion updates are different loops and different weights inside `slam`.
