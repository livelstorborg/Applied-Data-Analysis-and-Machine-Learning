# FYS-STK4155 – Applied Data Analysis and Machine Learning (Autumn 2025)

This repository contains all three projects completed for FYS-STK4155 – Applied Data Analysis and Machine Learning at the University of Oslo. The course covers statistical data analysis and machine learning through project-based work, moving from classical regression to neural networks and physics-informed deep learning.

## Group Members
- Simon Sætre Thommesen [simonsth]
- Carl Adam Falchenberg [cafalche]
- Henrik Haug [heh]
- Live Ljungqvist Storborg [livelst]

## Course Overview
The course introduces a variety of central algorithms and methods essential for studies of statistical data analysis and machine learning. The course is project-based and through the various projects, the students are exposed to fundamental research problems in these fields, with the aim to reproduce state-of-the-art scientific results. The students will learn to develop and structure large codes for studying these systems, get acquainted with computing facilities, and learn how to handle large scientific projects. Good scientific and ethical conduct is emphasized throughout the course.

## Repository Structure

```
Applied-Data-Analysis-and-Machine-Learning/
├── project1/   # Regression analysis of Runge's function
├── project2/   # Feed-forward neural networks vs. classical regression
├── project3/   # Physics-informed neural networks for the 1D heat equation
└── README.md
```

Each project is self-contained, with its own `pyproject.toml`/`uv.lock`, source code, notebook, report, and a dedicated README covering setup and usage in detail.

### [Project 1: Regression Analysis of Runge's Function](project1/)
Implements and compares OLS, Ridge, and Lasso regression for fitting Runge's function, alongside gradient descent optimizers (plain GD, Momentum, AdaGrad, RMSprop, ADAM) and stochastic gradient descent. Includes bootstrap and cross-validation analysis of the bias-variance tradeoff.
📄 Report: [`project1/Project1.pdf`](project1/Project1.pdf)

### [Project 2: Feed-Forward Neural Networks vs. Classical Regression](project2/)
Compares a custom feed-forward neural network implementation (varying architectures, optimizers, and regularization) against classical polynomial regression methods, then evaluates the network on MNIST digit classification.
📄 Report: [`project2/Project2.pdf`](project2/Project2.pdf)

### [Project 3: Physics-Informed Neural Networks for the 1D Heat Equation](project3/)
Implements a Physics-Informed Neural Network (PINN) with hard-enforced boundary conditions to solve the one-dimensional heat equation, benchmarked against a finite-difference reference solution across different architectures and activation functions.
📄 Report: [`project3/FYS_STK4155_Project_3.pdf`](project3/FYS_STK4155_Project_3.pdf)

## Tech Stack
- **Python 3.11+**, dependency management via [uv](https://docs.astral.sh/uv/)
- **NumPy / pandas** for numerical computing and data handling
- **scikit-learn** for classical ML utilities and benchmarking
- **matplotlib / seaborn** for visualization
- **JAX / Flax / Optax** for the PINN implementation in Project 3
- **Jupyter** notebooks for reproducing results end-to-end

## Getting Started
Each project uses [uv](https://docs.astral.sh/uv/) for dependency management. To run a project:

```bash
cd project1  # or project2 / project3
uv sync
uv run jupyter notebook
```

See each project's own README for detailed setup, usage, and structure:
- [project1/README.md](project1/README.md)
- [project2/README.md](project2/README.md)
- [project3/README.md](project3/README.md)

## Course Information
**Course**: FYS-STK3155/FYS-STK4155 – Applied Data Analysis and Machine Learning
**Institution**: University of Oslo

## License
This project is licensed under the [MIT License](LICENSE).
