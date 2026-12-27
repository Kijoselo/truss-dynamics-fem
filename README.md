# 2D frame dynamics with finite elements

A Python notebook that models the vibration of a small 2D frame and estimates damage in its bars. This is **coursework**.

## What it does

1. Builds a frame with 6 nodes, 10 beam elements and 18 degrees of freedom.
2. Calculates natural frequencies and vibration modes.
3. Simulates the response to a short load with the Newmark method, without damping.
4. Runs a Monte Carlo study in which the axial stiffness of each bar varies randomly (standard deviation of 20%).
5. Estimates which bar is damaged by fitting the model to a displacement signal.

## Results

| Mode | Natural frequency (Hz) |
|---|---|
| 1 | 36.65 |
| 2 | 56.20 |
| 3 | 65.00 |
| 4 | 78.57 |

An earlier version calculated the mass matrix with wrong bar lengths and directions, which gave 28.54 Hz for the first mode. This was corrected in December 2026.

## About the damage test

The "experimental" signal is **synthetic**: it comes from the same model, with a little noise added. The fit recovers a 30% stiffness loss in one bar, but this only tests the method. It does not validate the model against real measurements.

## How to run

1. Use Python 3.11 and install the packages:

   ```
   pip install numpy scipy matplotlib calfem-python jupyter
   ```

2. Open `Entrega_V4.ipynb` and run the cells in order. The Monte Carlo study uses 1,000 simulations; change `n_runs` to use more or fewer.

The notebook text is in Spanish.

## Author

José Antonio Parada Marín · [GitHub](https://github.com/Kijoselo)
