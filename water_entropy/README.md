# Entropy of Liquid Water as Predicted by the Two-Phase Thermodynamic Model and Data-Driven Many-Body Potentials

C.-H. Ho and F. Paesani.
[*J. Phys. Chem. B* **128**, 6885–6891 (2024)](https://doi.org/10.1021/acs.jpcb.4c03245).

- `in.*.water_box` files are LAMMPS input templates for MB-pol, MB-pol(2023), and nine pairwise-additive water models. Each template requires the structure file named in its `read_data` command.
- [`water_orientation.f90`](water_orientation.f90) calculates O–H orientational correlation functions from a `POSITION_CMD` trajectory. Set parameters such as the number of frames and molecules in [`input_orientation`](input_orientation).
- [`fit_ocf.py`](fit_ocf.py) fits an exponential to the first two columns of a correlation file and prints the fitted decay parameter. It uses NumPy and SciPy.
