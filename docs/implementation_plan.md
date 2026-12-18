# Implementation Plan: Landmark Detection and Tracking (SLAM)

## Project overview

This project implements 2D Graph SLAM. A robot records relative landmark measurements `[landmark_index, dx, dy]` and motion steps `[dx, dy]`. Those readings become linear constraints in an information matrix `omega` and a vector `xi`. The estimated robot poses and landmark positions are

```python
mu = np.linalg.solve(omega, xi)
```

Only `robot_class.py` and Notebook 3 are graded. Notebooks 1 and 2 teach the robot model and the constraint algebra.

## Existing file structure

```text
9_Landmark Detection & Tracking (SLAM)/
├── .github/workflows/manual.yml
├── docs/
│   ├── project_requirements.md
│   └── project_rubrics.md
├── images/
│   ├── constraints2D.png
│   ├── initial_constraints.png
│   ├── motion_constraint.png
│   ├── omega_xi.png
│   ├── omega_xi_constraints.png
│   ├── robot_world.png
│   └── solution.png
├── 1. Robot Moving and Sensing.ipynb
├── 2. Omega and Xi, Constraints.ipynb
├── 3. Landmark Detection and Tracking.ipynb
├── CODEOWNERS
├── helpers.py
├── LICENSE
├── README.md
├── requirements.txt
└── robot_class.py
```

`helpers.py` provides `display_world` and `make_data`. `make_data` collects `N - 1` records of `[measurements, [dx, dy]]` for `N` poses, and it retries until every landmark has been seen at least once.

## Existing implementation status

- `robot.move`, `robot.make_landmarks`, and `robot.rand` are complete. `move` adds `self.rand() * self.motion_noise` and rejects any step that would leave the world.
- `robot.sense` is a stub and always returns an empty list.
- Notebook 1 copies that same stub inside its own `robot` class. The notebook tells the reader to copy a finished `sense` into `robot_class.py`.
- Notebook 2 is a worked 1D Omega/Xi example. It has no TODOs.
- Notebook 3 `initialize_constraints` returns `omega = [0]` and `xi = [0]`.
- Notebook 3 `slam` returns `mu = None`.
- The final-pose Markdown cell is still `**Answer**: (Write your answer here.)`.
- Both official test calls are commented out. The expected poses and landmarks are printed in comments next to `test_data1` and `test_data2`.
- The host Python 3.14 install does not have NumPy or Jupyter. `requirements.txt` pins 2018 packages and contains `seaborn=0.9.0`, which is not valid pip syntax. Those pins are left unchanged. A local `.venv` supplies current compatible versions of the same libraries and is excluded from the submission zip.

## Missing functionality

1. `sense`: noisy `(dx, dy)` to each visible landmark, including `measurement_range == -1`.
2. `initialize_constraints`: zero `omega` and `xi` sized `2 * (N + num_landmarks)`, with the robot starting at the center of the world.
3. `slam`: measurement constraints, motion constraints, and `mu`.
4. Written answers in Notebook 1 (motion noise and measurement range) and Notebook 3 (final pose).
5. Execution outputs for all three notebooks, both test cases, and the written reports.

## Required modifications

- Implement `sense` in `robot_class.py` and in the robot class inside Notebook 1. Do not change `move`, landmark generation, or `helpers.py`.
- Implement `initialize_constraints` and `slam` in Notebook 3. Keep the original function signatures.
- Seed Notebook 3's data cell with `random.seed(0)` so the written pose comparison matches a fresh run. `helpers.py` uses the same `random` module.
- Uncomment the two existing test calls. Do not edit the test datasets or the commented expected values.
- Add short Markdown answers in Notebook 1 after the movement and sensing experiments.

Variable order, matching `get_poses_landmarks`:

- Pose at time `k`: x at `2k`, y at `2k + 1`.
- Landmark `L`: x at `2N + 2L`, y at `2N + 2L + 1`.

Constraint `b - a = delta` with weight `w` (`w = 1/noise`, not `1/noise**2`):

- `omega[a, a] += w`, `omega[b, b] += w`, `omega[a, b] -= w`, `omega[b, a] -= w`
- `xi[a] -= w * delta`, `xi[b] += w * delta`

Measurement uses the current pose as `a` and the landmark as `b`. Motion uses the current pose as `a` and the next pose as `b`. The initial pose uses strength `1` at the world center: `xi[0] = xi[1] = world_size / 2`.

`slam` iterates `len(data)`, which is `N - 1`, not `range(N)`.

## Implementation sequence

1. Create `.venv` and install NumPy, Matplotlib, pandas, seaborn, SciPy, Pillow, and Jupyter.
2. Implement and unit-check `sense`.
3. Answer Notebook 1 and execute Notebooks 1 and 2.
4. Implement `initialize_constraints` and `slam`.
5. Seed `make_data`, record the true and estimated final poses, and write the answer from those numbers.
6. Run both official tests at `atol=0.01`.
7. Execute all three notebooks from fresh kernels and keep the outputs.
8. Write the implementation report, test report, and seven-point rubric report.
9. Zip the notebooks, Python files, images, README, requirements, license, and `docs/`.

## Testing strategy

`sense` checks, run outside the notebooks:

- Zero measurement noise returns exact `landmark - robot` offsets.
- Nonzero noise changes `dx` and `dy`.
- A finite range drops landmarks whose noisy `|dx|` or `|dy|` exceeds the range.
- `measurement_range = -1` returns every landmark.
- Each item is `[landmark_index, dx, dy]`.

SLAM checks:

- `omega` and `xi` shapes follow `N`, `num_landmarks`, and `world_size`.
- Unknown entries start at 0. The first pose constraint is the world center.
- Test case 1: `slam(test_data1, 20, 5, 100.0, 2.0, 2.0)` matches the notebook's 20 poses and 5 landmarks within `0.01`.
- Test case 2: `slam(test_data2, 20, 5, 100.0, 2.0, 2.0)` matches the same way.
- `mu` shape is `(2 * (N + num_landmarks), 1)`.
- Notebook 2's printed `mu` matches `np.linalg.solve` on the example system.
- Notebook 3 is executed from a fresh kernel after the pose answer is filled, so the saved outputs and the written numbers come from the same seed.

## Completed work

The sequence above is done. `sense` is in `robot_class.py` and Notebook 1. `initialize_constraints` and `slam` are in Notebook 3. All three notebooks were executed from a fresh kernel and kept their outputs.

The solved `mu` for both official datasets matches the original Udacity Graph SLAM reference output for this same `test_data` within 0.01. It does not match the comment block printed in Notebook 3 within 0.01. Weight and sign changes cannot close that gap: equal motion and measurement weights already minimize it, and the constraint pattern is the symmetric update shown in `images/motion_constraint.png`. Those comment numbers are recorded as a discrepancy in `docs/test_report.md`, not as a change to the test data.
