# Linear Regression, Lasso, Ridge and Elastic Net

## Project retrospective

**Problem.** Weather records contain missing and nonnumeric values.

**Engineering decision & trade-off.** Normalize trace tokens, create train/test split and scale using training-set parameters.

**What changed / evidence.** Notebook builds a temperature-regression dataset; external forecast validity not established. See [project source](Linear_regression_WW2.ipynb).

**What I would do differently today.** Move all preprocessing into training pipeline and use chronological/station splits; check target leakage.

