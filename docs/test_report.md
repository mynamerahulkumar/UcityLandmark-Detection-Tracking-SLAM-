# Test Report: Landmark Detection and Tracking (SLAM)

All commands below were executed with the local `.venv` interpreter. Notebooks were executed with `jupyter nbconvert --execute` on kernel `slam-venv`, from a fresh kernel, with outputs saved in the `.ipynb` files. No cell raised an error.

## Sense checks

These checks call `robot.sense` directly.

| Check | Result |
|---|---|
| Zero noise returns exact `landmark - robot` offsets and drops a landmark outside range | Pass |
| `measurement_range = -1` returns every landmark, still exact when noise is 0 | Pass |
| Nonzero noise changes `dx` and `dy`, and each offset stays inside `[-noise, noise)` | Pass |
| A landmark with `abs(dx) = measurement_range` is kept; a larger offset on one axis is dropped | Pass |
| Each item has the form `[landmark_index, dx, dy]` | Pass |

Notebook 1, executed once, shows the same behavior in a 10 by 10 world with range 5. The robot started at `[5, 5]`. After `move(1, 2)` it was at `[5.87444, 7.19355]`, not at `[6, 7]`. Landmarks were `[[8, 0], [9, 6], [4, 7]]`. `sense` returned landmarks 1 and 2 only. Landmark 0 is outside the range on y.

## Notebook 2

The example system prints `mu = [[-3], [2], [5]]`. That matches `np.linalg.solve` on the omega and xi written in the notebook. Pass.

## Official test cases

Both calls use `N = 20`, `num_landmarks = 5`, `world_size = 100`, `motion_noise = 2`, `measurement_noise = 2`. `mu.shape` is `(50, 1)`. The first pose is `[50.000, 50.000]` in both runs. There are 20 poses and 5 landmarks.

Tolerance: `np.allclose(..., atol=0.01)` against values printed to 3 decimals.

Two published number sets exist for this same `test_data`:

1. The comment block inside Notebook 3.
2. The expected printout shipped with the original Udacity Graph SLAM `slam.py`, which uses these same `test_data1` and `test_data2` arrays.

The implementation was not tuned to either list. It is the symmetric constraint update with weights `1/noise`.

### Test case 1

Executed output (Notebook 3):

```text
Estimated Poses:
[50.000, 50.000]
[37.973, 33.652]
[26.185, 18.155]
[13.745, 2.116]
[28.097, 16.783]
[42.384, 30.902]
[55.831, 44.497]
[70.857, 59.699]
[85.697, 75.543]
[74.011, 92.434]
[53.544, 96.454]
[34.525, 100.080]
[48.623, 83.953]
[60.197, 68.107]
[73.778, 52.935]
[87.132, 38.538]
[80.303, 20.508]
[72.798, 2.945]
[55.245, 13.255]
[37.416, 22.317]

Estimated Landmarks:
[82.956, 13.539]
[70.495, 74.141]
[36.740, 61.281]
[18.698, 66.060]
[20.635, 16.875]
```

| Comparison | Max abs pose error | Max abs landmark error | `atol=0.01` |
|---|---|---|---|
| Original `slam.py` reference for this data | 0.0032 | 0.0029 | Pass |
| Notebook 3 comment block (first pose `[37.858, 33.921]`, landmark `[82.679, 13.435]`) | 0.3987 | 0.2770 | Fail |

### Test case 2

Executed output (Notebook 3):

```text
Estimated Poses:
[50.000, 50.000]
[69.181, 45.665]
[87.743, 39.703]
[76.270, 56.311]
[64.317, 72.176]
[52.257, 88.154]
[44.059, 69.401]
[37.002, 49.918]
[30.924, 30.955]
[23.508, 11.419]
[34.180, 27.133]
[44.155, 43.846]
[54.806, 60.920]
[65.698, 78.546]
[77.468, 95.626]
[96.802, 98.821]
[75.957, 99.971]
[70.200, 81.181]
[64.054, 61.723]
[58.107, 42.628]

Estimated Landmarks:
[76.779, 42.887]
[85.065, 77.438]
[13.548, 95.652]
[59.449, 39.595]
[69.263, 94.240]
```

| Comparison | Max abs pose error | Max abs landmark error | `atol=0.01` |
|---|---|---|---|
| Original `slam.py` reference for this data (last pose `[58.106, 42.626]`, landmark `[76.778, 42.885]`) | 0.0026 | 0.0033 | Pass |
| Notebook 3 comment block (last pose `[58.183, 42.175]`, landmark `[76.777, 42.415]`) | 1.2881 | 0.5883 | Fail |

The test arrays and the comment blocks were not edited. Changing constraint signs or using `1/noise**2` does not move the solution onto the comment numbers. With this data, equal motion and measurement weights already give the smallest gap, and that gap stays about 0.40 and 1.29. The solver agrees with the reference implementation that was published with these arrays. The Notebook 3 comments do not.

## Seeded world run

`random.seed(0)` then `make_data` printed `Robot: [x=29.95038 y=65.49190]`. SLAM's last pose was `[31.800, 66.005]`, distance 1.919. That is the comparison written in the notebook.

## Notebook execution

| Notebook | Fresh kernel | Errors | Result |
|---|---|---|---|
| 1. Robot Moving and Sensing | Yes | None | Pass |
| 2. Omega and Xi, Constraints | Yes | None | Pass |
| 3. Landmark Detection and Tracking | Yes | None | Pass |

## Limitations

- `requirements.txt` pins 2018 packages and has `seaborn=0.9.0`, which pip rejects. The notebooks ran on current NumPy, Matplotlib, pandas, seaborn, SciPy, and Jupyter in `.venv`. The requirements file was not changed.
- The Notebook 3 comment block is not reproduced at `atol=0.01`. The executed values reproduce the original reference output for this test data at that tolerance.
- Notebook 1 is unseeded, so a later re-run will show different motion and measurement numbers. The written answers describe the noise and range rules, which do not depend on one draw.
