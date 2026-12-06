# CO₂–H₂O Two-Body Reference Data

M. Riera, E. P. Yeh, and F. Paesani. “Data-Driven Many-Body Models for Molecular Fluids: CO₂/H₂O Mixtures as a Case Study.” [*J. Chem. Theory Comput.* **16**, 2246–2257 (2020)](https://doi.org/10.1021/acs.jctc.9b01175).

## Training set

The [two-body training set](2-body/co2_h2o_2b_training_set.xyz) contains **27,891 CO₂–H₂O dimers** from the archived `screened_800_1bmax_60-TS_deg4_H2O-CO2.xyz.bz2` file. Each frame has six atoms in the order O H H C O O. The XYZ comment line gives the total, two-body, and two one-body energies in kcal/mol.

The assembled file excludes 163 frames present in the recovered screened subsets. In each of those frames, the total energy differs from the sum of the two-body and one-body terms. The 27,891-frame count matches the archived `best_1_deg_4_filtered` fit log. The preprint reports 28,057 configurations, and the exact relationship between this archive and the published training set remains unverified. [Preprint, section 2.2](https://chemrxiv.org/engage/api-gateway/chemrxiv/assets/orp/resource/item/60c74643337d6c5764e27122/original/data-driven-many-body-models-for-molecular-fluids-co2-h2o-mixtures-as-a-case-study.pdf#page=10)

## Molpro example

This standalone example evaluates the two-body interaction energy at one DF-MP2/aug-cc-pVTZ optimized geometry. The archived Molpro 2015.1 jobs use CCSD(T)-F12b with aug-cc-pVTZ and aug-cc-pVQZ for extrapolation to the complete basis set limit. The manuscript describes aug-cc-pVDZ and aug-cc-pVTZ for the training dimers. [Optimized geometry](2-body/molpro_example/geometry.xyz) · [Preprint methods](https://chemrxiv.org/engage/api-gateway/chemrxiv/assets/orp/resource/item/60c74643337d6c5764e27122/original/data-driven-many-body-models-for-molecular-fluids-co2-h2o-mixtures-as-a-case-study.pdf#page=12)

| Calculation | Molpro input | Archived output | Logged `E_MB` (hartree) |
| --- | --- | --- | ---: |
| Full CO₂–H₂O dimer | [Input](2-body/molpro_example/dimer/input.inp) | [Log](2-body/molpro_example/dimer/input.log) | −264.79559584 |
| CO₂ with H₂O ghost basis functions | [Input](2-body/molpro_example/co2/input.inp) | [Log](2-body/molpro_example/co2/input.log) | −188.41596897 |
| H₂O with CO₂ ghost basis functions | [Input](2-body/molpro_example/h2o/input.inp) | [Log](2-body/molpro_example/h2o/input.log) | −76.37490860 |

Subtracting both monomer energies from the dimer energy gives a counterpoise-corrected interaction energy of **−0.00471827 hartree (−2.96076 kcal/mol)**.

Each input includes its geometry. To rerun a job with Molpro, copy its `input.inp` into a writable run directory and run `molpro -o rerun.log input.inp`. Compare the resulting `E_MB` with the archived value.
