# Alkali-Metal Ion–Water Training and Test Sets

The XYZ files contain two-body ion–water dimers and three-body ion–water–water trimers for lithium, sodium, potassium, rubidium, and cesium.

## Dataset references

- **Two-body sets for all five ions.** M. Riera, N. Mardirossian, P. Bajaj, A. W. Götz, and F. Paesani. [*J. Chem. Phys.* **147**, 161715 (2017)](https://doi.org/10.1063/1.4993213).
- **Three-body sodium and potassium sets.** D. Zhuang, M. Riera, R. Zhou, A. Deary, and F. Paesani. [*J. Phys. Chem. B* **126**, 9349–9360 (2022)](https://doi.org/10.1021/acs.jpcb.2c05674).
- **Three-body cesium set.** M. Riera, J. J. Talbot, R. P. Steele, and F. Paesani. [*J. Chem. Phys.* **153**, 044306 (2020)](https://doi.org/10.1063/5.0013101).


## Number of configurations
| Training Set | 2-body Train | 2-body Test | 3-body Train | 3-body Test |
|--------------|--------------|-------------|--------------|-------------|
| lithium      |  16535       |  455        |  40073       |  4011       |
| sodium       |  17723       |  427        |  25992       |  2000       |
| potassium    |  17598       |  405        |  41737       |  2000       |
| rubidium     |  14603       |  393        |  37416       |  3796       |
| cesium       |  15477       |  383        |  34441       |  2000       |

## Two-body Molpro examples

Each example is archived job `11255` for its ion. The training frame numbers below are 1-based. Each Molpro 2015.1 input includes the geometry and calculates the dimer, water, and ion energies in one job. The energies are extrapolated from triple- and quadruple-zeta basis sets to the complete basis set limit. The Li⁺ and Na⁺ examples use CCSD(T)-F12b. The K⁺, Rb⁺, and Cs⁺ examples use CCSD(T) with an effective core potential on the ion.

The input computes `IE_TQ` by subtracting the two extrapolated fragment energies from the extrapolated dimer energy and converting the result to kcal/mol. Each fragment uses its own basis, so the interaction energies are uncorrected for basis-set superposition error.

| System | Molpro input | Archived output | Geometry | Training frame | `IE_TQ` (kcal/mol) |
| --- | --- | --- | --- | ---: | ---: |
| Li⁺–H₂O | [Input](Lithium/2-body/molpro_example/input.inp) | [Log](Lithium/2-body/molpro_example/input.log) | [XYZ](Lithium/2-body/molpro_example/geometry.xyz) | 11,255 ([training XYZ](Lithium/2-body/li_2b_training_set.xyz)) | −12.07714033 |
| Na⁺–H₂O | [Input](Sodium/2-body/molpro_example/input.inp) | [Log](Sodium/2-body/molpro_example/input.log) | [XYZ](Sodium/2-body/molpro_example/geometry.xyz) | 11,254 ([training XYZ](Sodium/2-body/na_2b_training_set.xyz)) | −18.51673521 |
| K⁺–H₂O | [Input](Potassium/2-body/molpro_example/input.inp) | [Log](Potassium/2-body/molpro_example/input.log) | [XYZ](Potassium/2-body/molpro_example/geometry.xyz) | 11,217 ([training XYZ](Potassium/2-body/k_2b_training_set.xyz)) | −12.81951839 |
| Rb⁺–H₂O | [Input](Rubidium/2-body/molpro_example/input.inp) | [Log](Rubidium/2-body/molpro_example/input.log) | [XYZ](Rubidium/2-body/molpro_example/geometry.xyz) | 11,105 ([training XYZ](Rubidium/2-body/rb_2b_training_set.xyz)) | −5.80530540 |
| Cs⁺–H₂O | [Input](Cesium/2-body/molpro_example/input.inp) | [Log](Cesium/2-body/molpro_example/input.log) | [XYZ](Cesium/2-body/molpro_example/geometry.xyz) | 11,099 ([training XYZ](Cesium/2-body/cs_2b_training_set.xyz)) | −1.78540813 |

To rerun an example, copy `input.inp` into a writable run directory and run `molpro -o rerun.log input.inp`. Compare `IE_TQ` in the output with the value above. The Li⁺ and Cs⁺ input files request `512 M` words of memory, while their archived logs record `256 M`. Machine-specific metadata has been redacted from the logs.
