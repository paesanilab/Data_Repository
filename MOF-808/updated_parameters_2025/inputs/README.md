# Input Files

`in.mof_water` is the hydrated MOF-808 example. Its active water model is MB-pol evaluated through MBX:

- atom types 12/13 are mapped as O/H/H for the MBX `h2o` monomer;
- water bond and angle coefficients are zero because MBX supplies the monomer energy;
- the existing MOF LJ coefficients remain active through `lj/cut` in the hybrid pair style;
- H2O–MOF LJ terms use Lorentz–Berthelot mixing with O-O `(sigma, epsilon) = (3.26393 A, 0.26948 kcal/mol)` and H-H `(2.68354 A, 3.7e-10 kcal/mol)` site parameters;
- the timestep is 0.5 fs for flexible MB-pol water, with SHAKE restricted to the MOF framework;

`in.empty_mof` is the empty-framework example. Copy [`PAIR_COEFFICIENTS_EMPTY_MOF`](../force_field/PAIR_COEFFICIENTS_EMPTY_MOF) into the run directory with its original filename.

For `in.mof_water`, copy [`PAIR_COEFFICIENTS`](../force_field/PAIR_COEFFICIENTS) into the run directory with its original filename. It contains the MOF coefficients and the H2O–MOF mixed terms. Both inputs also read the corresponding [structure file](../structure/README.md), [`coefficients`](../force_field/coefficients), and [`mbx.json`](mbx.json) from the run directory.
