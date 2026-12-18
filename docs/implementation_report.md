# Implementation Report: Landmark Detection and Tracking (SLAM)

## Project overview

The robot moves in a square world and records two kinds of readings: relative landmark offsets `[landmark_index, dx, dy]` and intended motion `[dx, dy]`. Graph SLAM turns those readings into a linear system. `omega` stores constraint weights and `xi` stores the weighted offsets. The estimated poses and landmark positions are `mu = np.linalg.solve(omega, xi)`.

## Robot sensing

`sense` in `robot_class.py`, and the same method in Notebook 1, walks every landmark. For landmark `i` at `(lx, ly)` and the robot at `(x, y)`:

```text
dx = lx - x + rand() * measurement_noise
dy = ly - y + rand() * measurement_noise
```

`rand()` returns a value in `[-1, 1)`, which is the same noise pattern `move` already uses. The measurement is kept when `measurement_range == -1`, or when both `abs(dx)` and `abs(dy)` are at most `measurement_range`. Each kept item is `[i, dx, dy]`.

`__init__`, `move`, `make_landmarks`, and `helpers.py` were left as they were.

## Omega and Xi

Notebook 2 builds a 3-pose example and solves it. A fresh run prints

```text
[[-3.]
 [ 2.]
 [ 5.]]
```

That is the solution of the supplied system: `x0 = -3`, `x1 - x0 = 5`, `x2 - x1 = 3`. The project uses the symmetric 2D form from `images/motion_constraint.png` instead of that one-directional chain, because each pose is tied to several measurements and those constraints have to be added together.

## Constraint initialization

`initialize_constraints(N, num_landmarks, world_size)` sets

```text
rows = 2 * (N + num_landmarks)
omega.shape == (rows, rows)
xi.shape == (rows, 1)
```

Every entry starts at 0. The robot starts at the center, with strength 1:

```text
omega[0, 0] = omega[1, 1] = 1
xi[0] = xi[1] = world_size / 2
```

Order is interlaced pose `(x, y)` for times `0 .. N-1`, then interlaced landmark `(x, y)`. That is the order `get_poses_landmarks` reads.

## Sensor measurement updates

`slam` loops over `len(data)`, which is `N - 1` records. At record `k` the robot is at pose `k`. For measurement `[L, dx, dy]`:

- pose x, y: `2k`, `2k + 1`
- landmark x, y: `2N + 2L`, `2N + 2L + 1`
- weight: `1.0 / measurement_noise`

The constraint is `landmark - robot = (dx, dy)`.

## Motion updates

The same record's motion `[dx, dy]` links pose `k` to pose `k + 1` with weight `1.0 / motion_noise`. The constraint is `next - current = (dx, dy)`.

For a scalar constraint `b - a = delta` with weight `w`, both axes use:

```text
omega[a, a] += w
omega[b, b] += w
omega[a, b] -= w
omega[b, a] -= w
xi[a] -= w * delta
xi[b] += w * delta
```

## Final solution

```python
mu = np.linalg.solve(omega, xi)
```

`mu` has shape `(2 * (N + num_landmarks), 1)`. Landmark coordinates from `make_data` are not used in the solve. They are only printed so the estimate can be compared afterward.

## Final robot pose comparison

Notebook 3 seeds `random.seed(0)` before `make_data`, with `N = 20`, 5 landmarks, `world_size = 100`, and motion and measurement noise of 2.0. The executed notebook prints:

- True landmarks: `[[84, 76], [42, 26], [51, 40], [78, 30], [48, 58]]`
- True final pose: `Robot: [x=29.95038 y=65.49190]`
- SLAM final pose: `[31.800, 66.005]`
- SLAM landmarks: `[84.328, 76.044]`, `[42.360, 26.408]`, `[51.432, 40.080]`, `[79.089, 30.086]`, `[48.369, 57.688]`

The Euclidean distance between the true final pose and the SLAM pose is 1.919. Motion noise and measurement noise accumulate over 19 moves. The solver returns the weighted compromise of those soft constraints, with the start held by a strength-1 anchor, so the estimate is close to the truth and is not equal to it.
