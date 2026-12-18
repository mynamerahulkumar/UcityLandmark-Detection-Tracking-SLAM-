# CURSOR AGENT PROMPT: COMPLETE U D A C I T Y SLAM PROJECT END TO END

## 1. Your Role

Act as a Senior Robotics Engineer, Python Developer, SLAM Specialist, Jupyter Notebook Expert, and Udacity Project Reviewer.

Your responsibility is to completely implement, execute, debug, test, validate, and prepare the existing Udacity project:

**Landmark Detection & Robot Tracking (SLAM)**

Work directly inside the existing project repository opened in Cursor.

Your objective is to complete the entire project according to:
- Original Udacity project instructions.
- Existing project architecture and source code.
- All three provided Jupyter notebooks.
- Official seven-point grading rubric.
- Existing test datasets and expected results.
- Final submission requirements.

Do not simply explain how to complete the project. Actually implement and execute the required code.

---

## 2. Existing Project Structure

The attached screenshot shows the following project structure:

```text
9_LANDMARK DETECTION & TRACKING/
│
├── .github/
│
├── docs/
│
├── images/
│   ├── constraints2D.png
│   ├── initial_constraints.png
│   ├── motion_constraint.png
│   ├── omega_xi_constraints.png
│   ├── omega_xi.png
│   ├── robot_world.png
│   └── solution.png
│
├── 1. Robot Moving and Sensing.ipynb
├── 2. Omega and Xi, Constraints.ipynb
├── 3. Landmark Detection and Tracking.ipynb
│
├── CODEOWNERS
├── helpers.py
├── LICENSE
├── README.md
├── requirements.txt
└── robot_class.py
```

Use the actual existing filenames and folder names.

### Important instructions

Before modifying anything:

1. Inspect the complete repository.
2. Read README.md.
3. Read the complete robot_class.py.
4. Read helpers.py.
5. Read requirements.txt.
6. Inspect every Markdown and code cell in all three notebooks.
7. Inspect all existing TODO comments.
8. Inspect the images folder and understand the supplied Omega, Xi, motion constraint, and solution diagrams.
9. Identify existing test datasets and expected outputs.
10. Understand how the provided helper functions are used.

Do not assume that the screenshot contains the complete repository. Inspect the actual files.

Do not create duplicate notebooks or unnecessary alternative implementations.

Preserve the original project architecture.

---

## 3. Understand the Project Objective

The project implements 2D Graph SLAM (Simultaneous Localization and Mapping).

The objective is to estimate:
- Robot positions over time.
- Landmark positions in the environment.

The robot receives two types of information:

1. Sensor measurements: relative distances between the robot and detected landmarks.
2. Motion measurements: robot movement in X and Y directions.

The implementation must combine both types of information to estimate the robot's trajectory and landmark locations.

### Understand the mathematical foundation

Two important matrices are used:

**Omega (Ω):** Constraint or information matrix.

**Xi (ξ):** Measurement information vector.

The final solution is:

```python
mu = np.linalg.solve(omega, xi)
```

This is the numerically stable equivalent of:

```text
mu = Omega^(-1) * Xi
```

Study the supplied diagrams before implementing the constraint equations.

Use the original project's variable ordering and indexing consistently throughout the implementation.

---

# 4. OFFICIAL U D A C I T Y GRADING RUBRIC – EXACTLY 7 CRITERIA

The following are the seven official grading criteria.

You must implement every criterion independently and ensure that the original submission requirements are satisfied.

Do not combine, remove, rename, or change the meaning of these seven criteria.

## robot_class.py: Implementation of sense

| No. | Criteria | Submission Requirements |
|---|---|---|
| 1 | Implement the `sense` function for the robot class. | Implement the `sense` function to complete the robot class found in the `robot_class.py` file. This implementation should account for a given amount of `measurement_noise` and the `measurement_range` of the robot. This function should return a list of values that reflect the measured distance (dx, dy) between the robot's position and any landmarks it sees. One item in the returned list has the format: `[landmark_index, dx, dy]`. |

## Notebook 3: Implementation of initialize_constraints

| No. | Criteria | Submission Requirements |
|---|---|---|
| 2 | Initialize constraint matrices. | Initialize the array `omega` and vector `xi` such that any unknown values are `0` the size of these should vary with the given `world_size`, `num_landmarks`, and time step, `N` parameters. |

## Notebook 3: Implementation of slam

| No. | Criteria | Submission Requirements |
|---|---|---|
| 3 | Iterate through the generated `data` and update the constraints as you read in sensor measurement data. | The values in the constraint matrices should be affected by sensor measurements *and* these updates should account for uncertainty in sensing. |
| 4 | Update the constraint matrices as you read robot motion data. | The values in the constraint matrices should be affected by motion `(dx, dy)` and these updates should account for uncertainty in motion. |
| 5 | `slam` returns a list of robot and landmark positions, `mu`. | The values in `mu` will be the x, y positions of the robot over time and the estimated locations of landmarks in the world. `mu` is calculated with the constraint matrices `omega^(-1)*xi`. |
| 6 | Answer question about the final robot pose. | Compare the `slam`-estimated and *true* final pose of the robot; answer why these values might be different. |
| 7 | `slam` passes all provided tests. | There are two provided `test_data` cases, test your implementation of slam on them and see if the result matches. |

**These are the exact seven official criteria. All seven must be completed.**

---

# 5. PHASE 1 – Environment and Repository Inspection

Inspect the existing Python environment and dependencies.

Read requirements.txt and verify that all required packages are available.

Check:
- Python version.
- NumPy.
- Matplotlib.
- Jupyter.
- Any other packages used by the supplied notebooks.

Do not unnecessarily upgrade packages or replace working dependencies.

If something is missing, install only the required dependencies.

Check whether the notebooks can execute using the current kernel.

Create:

`docs/implementation_plan.md`

Include:
- Project overview.
- Existing file structure.
- Existing implementation status.
- Missing functionality.
- Required modifications.
- Implementation sequence.
- Testing strategy.

---

# 6. PHASE 2 – Complete robot_class.py

File:

`robot_class.py`

Locate the existing:

```python
class robot:
```

Find the incomplete:

```python
def sense(self):
```

Implement the complete function.

### Requirements

1. Iterate through all landmarks.
2. Calculate relative X and Y distances.
3. Add independent measurement noise to dx and dy.
4. Use the existing `self.rand()` method.
5. Respect `self.measurement_range`.
6. Support measurement_range = -1, which means all landmarks are visible.
7. Return the exact required structure:

```python
[
    [landmark_index, dx, dy],
    [landmark_index, dx, dy]
]
```

Noise must follow the existing project convention:

```python
self.rand() * self.measurement_noise
```

Respect the original starter code and its expected behavior.

Do not unnecessarily modify:
- Constructor.
- Robot movement.
- Landmark generation.
- Existing helper functions.

### Test the implementation

Verify:
- Zero measurement noise.
- Nonzero measurement noise.
- Different measurement ranges.
- Unlimited measurement range.
- Multiple landmarks.
- Landmarks outside the visible range.
- Correct return structure.

Make sure the original robot simulation works.

---

# 7. PHASE 3 – Complete Notebook 1: Robot Moving and Sensing

File:

`1. Robot Moving and Sensing.ipynb`

This notebook is for exploring the robot simulation.

Inspect every cell and complete all requested TODOs.

Requirements:

1. Robot initialization.
2. Initial robot position.
3. Robot movement.
4. Motion noise.
5. World boundary checking.
6. Landmark generation.
7. Landmark visualization.
8. Sensor measurements.
9. Measurement noise.
10. Measurement range.

Execute the notebook from beginning to end.

Preserve the original educational content.

Answer any unanswered questions in the notebook.

Do not unnecessarily change already-working code.

---

# 8. PHASE 4 – Complete Notebook 2: Omega and Xi, Constraints

File:

`2. Omega and Xi, Constraints.ipynb`

Inspect and execute all notebook cells.

Understand and verify:

1. Omega matrix.
2. Xi vector.
3. Initial pose constraints.
4. Motion constraints.
5. Sensor measurement constraints.
6. Relationships between robot positions.
7. Relationships between robot positions and landmarks.
8. Solving the system of linear equations.

Use the provided images to understand the expected mathematical operations.

Preserve the original educational structure and explanations.

Complete any requested TODOs or unanswered questions.

---

# 9. PHASE 5 – Implement initialize_constraints() in Notebook 3

File:

`3. Landmark Detection and Tracking.ipynb`

Locate:

```python
def initialize_constraints(N, num_landmarks, world_size):
```

Complete this function.

### Requirements

Initialize Omega and Xi with dynamic dimensions.

Total unknown variables:

```python
num_variables = 2 * (N + num_landmarks)
```

Omega:

```python
omega.shape == (num_variables, num_variables)
```

Xi:

```python
xi.shape == (num_variables, 1)
```

All unknown values must initially be zero.

### Initial robot pose

The robot starts at the center of the world.

```python
initial_x = world_size / 2.0
initial_y = world_size / 2.0
```

Initialize the initial pose constraints correctly.

The initial robot position is known, so apply the appropriate initial confidence constraints.

### Dynamic dimensions

The implementation must work with different:
- N values.
- Number of landmarks.
- World sizes.

Do not hardcode dimensions.

Execute the existing matrix visualization cells and verify the output.

---

# 10. PHASE 6 – Implement slam() in Notebook 3

Find the existing function:

```python
def slam(data, N, num_landmarks, world_size,
         motion_noise, measurement_noise):
```

Complete the function while preserving its original function signature.

The implementation must process sensor measurements and robot movements to construct the complete SLAM constraint system.

## A. Initialize Omega and Xi

Use:

```python
omega, xi = initialize_constraints(
    N,
    num_landmarks,
    world_size
)
```

## B. Understand the input data

Inspect the actual generated data structure.

The project uses:

```python
data[i][0]  # Sensor measurements

data[i][1]  # Robot movement [dx, dy]
```

Understand the number of records and how they correspond to the N robot poses.

Do not assume that the number of movement records equals the number of robot poses.

## C. Sensor measurement constraints

For every time step, process every visible landmark.

Measurement format:

```python
[landmark_index, dx, dy]
```

Use the original project variable ordering.

Robot pose indices:

```python
pose_x = 2 * time_step
pose_y = pose_x + 1
```

Landmark indices:

```python
landmark_x = 2 * N + 2 * landmark_index
landmark_y = landmark_x + 1
```

Calculate measurement constraint weights using the project's uncertainty convention:

```python
measurement_weight = 1.0 / measurement_noise
```

Update Omega and Xi using the mathematically correct constraint signs.

Ensure:
- Correct landmark indexing.
- Correct robot pose indexing.
- Correct X coordinate updates.
- Correct Y coordinate updates.
- All available measurements are processed.
- Measurement uncertainty is accounted for.

## D. Robot motion constraints

For each time step, process the robot movement:

```python
dx, dy = data[time_step][1]
```

Calculate the next pose:

```python
next_pose_x = 2 * (time_step + 1)
next_pose_y = next_pose_x + 1
```

Calculate motion constraint weight:

```python
motion_weight = 1.0 / motion_noise
```

Update Omega and Xi using the correct mathematical signs.

Ensure:
- Motion connects consecutive robot poses.
- X movement is processed correctly.
- Y movement is processed correctly.
- Motion uncertainty is accounted for.
- Every movement record is processed.

## E. Calculate mu

After processing all measurements and movements:

```python
mu = np.linalg.solve(omega, xi)
```

Return the estimated solution.

The output must contain:

1. X and Y positions of all robot poses.
2. X and Y positions of all landmarks.

Expected shape:

```python
mu.shape == (2 * (N + num_landmarks), 1)
```

Ensure the initial pose is correctly estimated.

Do not use hidden ground-truth landmark coordinates to calculate the estimated solution.

---

# 11. PHASE 7 – Answer the Final Robot Pose Question

Find the existing final pose question in Notebook 3.

The question asks:

"How far away is your final pose (as estimated by SLAM) compared to the true final pose? Why do you think these poses are different?"

Provide a complete answer in the existing Markdown answer cell.

Include:
- Actual final robot position.
- SLAM-estimated final robot position.
- Difference between the two positions.
- Measurement noise.
- Motion noise.
- Accumulated estimation uncertainty.
- Why the estimated position may differ from the true position.

Use actual execution results.

Do not invent numerical values.

---

# 12. PHASE 8 – Execute Both Provided Test Cases

This phase is mandatory.

Locate the two original test datasets in Notebook 3.

Do not modify the original datasets or expected results.

### Test Case 1

Execute the original first test case using its provided parameters.

Verify:
- Estimated robot poses.
- Estimated landmark positions.
- Initial robot pose.
- Output dimensions.
- Expected numerical results.

### Test Case 2

Execute the original second test case using its provided parameters.

Verify:
- Estimated robot poses.
- Estimated landmark positions.
- Initial robot pose.
- Output dimensions.
- Expected numerical results.

Use the original test code and expected results in the notebook.

Where appropriate, use numerical comparison:

```python
np.allclose(actual, expected, atol=0.01)
```

Account for rounding in the notebook's displayed expected values.

### If a test fails

Do not change expected outputs.

Investigate:
1. Matrix dimensions.
2. Robot pose indexing.
3. Landmark indexing.
4. Sensor constraint signs.
5. Motion constraint signs.
6. Measurement noise weights.
7. Motion noise weights.
8. Data iteration order.
9. Matrix numerical stability.

Fix the implementation and rerun both tests.

Do not declare the project successful until both test cases have actually passed.

---

# 13. PHASE 9 – Execute and Validate All Notebooks

Run all three notebooks from beginning to end.

### Notebook 1
- Robot movement works.
- Landmark generation works.
- Sensor detection works.
- Noise is handled correctly.
- No execution errors.

### Notebook 2
- Omega examples work.
- Xi examples work.
- Constraint demonstrations work.
- Mathematical examples execute successfully.

### Notebook 3
- initialize_constraints() works.
- slam() works.
- Sensor updates work.
- Motion updates work.
- Final mu is calculated correctly.
- Robot poses are extracted correctly.
- Landmark positions are extracted correctly.
- Visualizations work.
- Final pose question is answered.
- Both test cases pass.

Ensure that Notebook 3 can execute from a fresh kernel without depending on variables from previous sessions.

Preserve useful execution outputs in the final notebooks.

---

# 14. PHASE 10 – Code Quality and Documentation

Review all modified files.

Ensure:
- Correct Python syntax.
- Correct indentation.
- Correct matrix indexing.
- Meaningful variable names.
- Appropriate comments.
- No unnecessary duplicate implementations.
- No unresolved required TODOs.
- No unnecessary changes to original code.
- No hidden dependency on previous notebook execution.

Create:

`docs/implementation_report.md`

Include:
- Project overview.
- SLAM implementation.
- Robot sensing.
- Omega and Xi.
- Constraint initialization.
- Sensor measurement updates.
- Motion updates.
- Final solution calculation.
- Final robot pose comparison.

Create:

`docs/test_report.md`

Include:
- Test Case 1 execution.
- Test Case 1 expected and actual results.
- Test Case 2 execution.
- Test Case 2 expected and actual results.
- Numerical tolerances.
- Pass/fail status.
- Any remaining limitations.

Only report actual executed results.

---

# 15. PHASE 11 – FINAL SEVEN-POINT RUBRIC EVALUATION

Create a final rubric compliance report.

Use exactly seven criteria and preserve their original descriptions.

| No. | Official Rubric Criterion | Implementation File | Evidence | Status |
|---|---|---|---|---|
| 1 | Implement the `sense` function for the robot class. | robot_class.py | Sensor tests | Pass/Fail |
| 2 | Initialize constraint matrices. | Notebook 3 | Omega and Xi initialization | Pass/Fail |
| 3 | Iterate through the generated `data` and update the constraints as you read in sensor measurement data. | Notebook 3 – slam() | Sensor constraint tests | Pass/Fail |
| 4 | Update the constraint matrices as you read robot motion data. | Notebook 3 – slam() | Motion constraint tests | Pass/Fail |
| 5 | `slam` returns a list of robot and landmark positions, `mu`. | Notebook 3 – slam() | Estimated pose and landmark results | Pass/Fail |
| 6 | Answer question about the final robot pose. | Notebook 3 | Completed Markdown answer | Pass/Fail |
| 7 | `slam` passes all provided tests. | Notebook 3 | Both provided test cases | Pass/Fail |

Do not combine Rubrics 3 and 4.

All seven must be evaluated independently.

Do not mark any criterion as passed without implementation evidence.

If a criterion cannot be verified, mark it as Blocked or Not Verified rather than Pass.

---

# 16. PHASE 12 – Final Submission Preparation

Prepare the complete project for Udacity submission.

Requirements:

1. Save all modified Python files.
2. Save all completed notebooks.
3. Ensure Notebook 3 includes its execution outputs.
4. Ensure robot_class.py includes the complete sense implementation.
5. Preserve helpers.py and other required supporting files.
6. Preserve original project instructions and documentation.
7. Exclude unnecessary temporary files, Python caches, and virtual environments.
8. Follow the original submission instructions in README.md and the final notebook.

Create a ZIP archive containing the necessary project files.

Follow the submission instructions in the existing project rather than inventing a different submission format.

Do not automatically upload or submit the project to Udacity.

---

# 17. IMPORTANT EXECUTION RULES

You must act as an autonomous coding agent.

Do not stop after repository inspection.

Do not stop after generating an implementation plan.

Do not simply provide code snippets for the user to copy.

Actually modify the existing files, execute the notebooks, run the tests, debug failures, and prepare the final submission.

Follow this sequence:

1. Inspect the complete repository.
2. Create implementation plan.
3. Implement robot_class.py.
4. Complete Notebook 1.
5. Complete and validate Notebook 2.
6. Implement initialize_constraints().
7. Implement slam().
8. Complete the final pose answer.
9. Execute Test Case 1.
10. Execute Test Case 2.
11. Fix any failures.
12. Execute all notebooks from fresh kernels.
13. Evaluate all seven official rubric criteria.
14. Create documentation.
15. Prepare final ZIP archive.

### Do not:

- Change the original test data to force successful results.
- Hardcode expected robot or landmark coordinates.
- Replace the original SLAM algorithm with an unrelated approach.
- Delete existing project files.
- Change original function signatures unnecessarily.
- Ignore measurement or motion uncertainty.
- Skip notebook execution.
- Claim tests passed without execution.
- Mark unverified rubric criteria as completed.

If execution is blocked by an environment issue, clearly report it and continue with other tasks that can be completed.

---

# 18. FINAL RESPONSE AFTER COMPLETION

When all work is finished, provide a concise but detailed completion report.

Include:

### A. Implementation Summary
- Files modified.
- Functions implemented.
- Notebooks completed.
- Documentation created.

### B. Test Results
- Test Case 1: Pass/Fail.
- Test Case 2: Pass/Fail.
- Notebook execution: Pass/Fail.
- Fresh kernel execution: Pass/Fail.

### C. Seven-Point Rubric
Show all seven official criteria with individual completion status and evidence.

### D. Remaining Issues
Clearly mention any unresolved problems or execution limitations.

### E. Submission
Provide the exact path of the generated ZIP archive and list its contents.

**FINAL OBJECTIVE:**

Deliver a fully implemented, executable, tested, documented, and submission-ready Udacity Landmark Detection & Tracking (SLAM) project that satisfies all seven official grading rubric criteria and the original project instructions.