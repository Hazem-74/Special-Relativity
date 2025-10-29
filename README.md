# Special-Relativity

This repository contains Python scripts that demonstrate fundamental concepts of Special Relativity through interactive visualizations and analytical solutions. Originally developed as Jupyter notebooks, these scripts provide illustrative ways to understand phenomena such as Lorentz transformations, time dilation, length contraction, and the relativity of simultaneity.

## Contents

*   [`Minkowski Diagram with Lorentz Boost-converted-for-readme.py`](#minkowski-diagram-with-lorentz-boost)
*   [`Twin Paradox-converted-for-readme.py`](#twin-paradox)

---

### Minkowski Diagram with Lorentz Boost

This script generates an animated Minkowski diagram that visualizes how spacetime coordinate systems transform under a Lorentz boost. It effectively demonstrates the "shearing" of the `x'` and `ct'` axes of a moving reference frame towards the light cone as its velocity approaches the speed of light.

**Key Concepts Demonstrated:**
*   **Minkowski Spacetime**: A 2D representation of spacetime with an `x` (space) and `ct` (time) axis.
*   **Light Cone**: The paths of light rays, represented by diagonal lines at 45 degrees.
*   **Lorentz Transformation**: The mathematical transformation between measurements made in different inertial frames.
*   **Rapidity ($\theta$)**: An additive parameter for relative velocities, defined as $\theta = \text{arctanh}(v/c)$, simplifying Lorentz transformations.
*   **Relativity of Simultaneity**: Implicitly shown as the `x'` axis (representing events simultaneous in the moving frame) tilts with increasing velocity.

**Methodology:**
The script sets up a static Minkowski diagram with fixed `x` and `ct` axes and light cones. It then animates a second, moving reference frame whose velocity `v` (expressed as $\beta = v/c$) varies from approximately $-0.99c$ to $+0.99c$. For each step, the script calculates the orientation of the moving frame's `ct'` and `x'` axes using hyperbolic functions ($\sinh\theta$, $\cosh\theta$). The animation dynamically updates the arrows, labels, and tick marks for these axes, maintaining their visual Minkowski-orthogonality, and displays the current velocity in the title. The entire sequence is saved as an animated GIF.

**Output:**
An animated GIF named `minkowski_boost.gif` visualizing the Lorentz boost.

---

### Twin Paradox

This script provides an analytical explanation and a spacetime diagram visualization of the classic Twin Paradox. It thoroughly analyzes the scenario from both the stationary twin's (Alice's) and the traveling twin's (Bob's) perspectives, explaining why the traveling twin ages less upon reunion.

**Key Concepts Demonstrated:**
*   **Time Dilation**: The phenomenon where a moving clock is observed to run slower relative to a stationary observer.
*   **Length Contraction**: The apparent shortening of an object in its direction of motion as observed from a different inertial frame.
*   **Worldlines**: The paths of objects through spacetime.
*   **Relativity of Simultaneity**: How observers in different inertial frames disagree on which events are simultaneous. This is explicitly highlighted by the "simultaneity jump" that occurs during Bob's turnaround.
*   **Inertial vs. Non-Inertial Frames**: The resolution of the paradox hinges on the fact that the traveling twin (Bob) undergoes acceleration during his turnaround, making his journey non-inertial.

**Methodology:**
The script begins by detailing the Twin Paradox problem with specific parameters ($v=0.8c$, $L=12$ light-years). It calculates Alice's total elapsed time and Bob's total proper time from Alice's (inertial) frame, applying time dilation. It then explores Bob's perspective, calculating length-contracted distances and discussing the complex effect of the "simultaneity jump" during his turnaround on his perception of Alice's age.

The visualization component generates a spacetime diagram:
*   Alice's worldline is plotted as a straight vertical line.
*   Bob's worldline is shown as two distinct segments: an outbound leg and an inbound leg.
*   Bob's coordinate axes (`x'` and `ct'`) are drawn at his departure point (for the outbound journey) and at his turnaround point (for the inbound journey), illustrating his instantaneous inertial frames.
*   Dashed lines of simultaneity (Minkowski-orthogonal to Bob's `ct'` axis) are drawn along Bob's path. These lines visually depict how Bob's perception of "simultaneous" events on Earth changes over time, especially emphasizing the discontinuity at his turnaround, which accounts for the observed age difference.

**Output:**
A static matplotlib plot displaying the spacetime diagram of the Twin Paradox.

---

## Setup and Usage

To run these scripts, you will need Python 3 and the following scientific computing libraries:

```bash
pip install numpy matplotlib pillow
```

Navigate to the `Special-Relativity` directory in your terminal and execute the desired script:

```bash
# To generate the animated Minkowski diagram GIF:
python "Minkowski Diagram with Lorentz Boost-converted-for-readme.py"

# To display the Twin Paradox spacetime diagram:
python "Twin Paradox-converted-for-readme.py"
```

The `Minkowski Diagram with Lorentz Boost` script will generate a GIF named `minkowski_boost.gif` in the same directory. The `Twin Paradox` script will open a matplotlib window displaying the spacetime diagram.

## Author

Hazem-74
