# Nonparametric Additive Causal Discovery via Residual-Based Order Search

This repository provides the official R implementation for the thesis **"Nonparametric Additive Causal Discovery via Residual-Based Order Search"** by **Hyebin Kim**.

## Overview

The codebase implements the Top-Down Layering via Screened Residuals algorithm for causal discovery in fully additive nonlinear noise models. It integrates low-dimensional penalized cubic B-spline projections, standardized distance covariance testing, two-pass variance-screened safe sets, and split-sample permutation pruning.

## File Structure

- `00_packages.R`: Loads required R packages and configures parallel execution.
- `01_data_generator.R`: Generates synthetic DAG topologies and additive noise data across linear, cosine, and mixed regimes.
- `02_algorithms_split.R`: Implements the two-pass Top-Down Layering via Screened Residuals algorithm and split-sample permutation pruning.
- `03_metrics.R`: Computes Hamming Distance, Precision, Recall, Matthews Correlation Coefficient, and Exact Recovery Rate.
- `04_simulation_split.R`: Main driver script that sources the four files above and runs the Monte Carlo simulations.

## Requirements

- R version 4.2 or higher
- Required R packages: `mgcv`, `energy`, `dplyr`, `digest`, `foreach`, `doParallel`

## How to Run

1. Place all `.R` files in the same working directory.
2. Open `04_simulation.R` and configure the sample size `n`, graph topology `graph_type`, functional regime `func_type`, sample split ratio, and replication count `R`.
3. Run `04_simulation.R` in R or RStudio.

## Note on Baselines

Baseline comparisons reported in the thesis use standard implementations of CAM, RESIT, and Opt-LiNGAM following their respective original papers.
