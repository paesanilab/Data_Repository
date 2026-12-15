# MB-nrg dipeptide data

Training and test sets of the MB-nrg many-body polynomial fits (PIPs) for the peptide fragments, and the
phi/psi (Ramachandran) potential-energy scans of 20 capped dipeptides (Ace-X-NMe) with four methods.
All energies are in kcal/mol, all coordinates in Angstrom.

```
data/
  training_set/<fragment>.xyz                        87 files   training set of each fit
  test_set/<fragment>.xyz                            87 files   test set of the same fit
  ramachandran/<RES>/<method>/<RES>_<method>.xyz     20 dipeptides x 4 methods
  ramachandran/index.csv                             frame counts per dipeptide
```

## training_set and test_set

One file per fragment, the same name in both folders. A fragment is a piece of a peptide made of one, two or three
neighbouring building blocks, so each file belongs to a one-body (18 files), two-body (27) or three-body (42) fit.
The name concatenates the blocks, e.g. `CONH` (peptide group), `CH3`, `CH2CH2`, `CH3CHCONH` (CH3, CH and CONH
joined), `CH2imidazole`, `CHCH2indole`. The names are the names of the polynomial files of the MB-nrg library.

Each file is a multi-frame xyz file (extended mbfit format):

```
<number of atoms>
<ref_energy> <weight_energy>
<element> <x> <y> <z> [<atom label> <connectivity ...>]     (one line per atom)
```

* `ref_energy`: reference (quantum-chemical) energy of the structure that the fit is trained to, in kcal/mol.
* `weight_energy`: energy, in kcal/mol and relative to the lowest-energy structure, that is used to weight the
  structure in the fit. For the one-body fragments the two numbers are identical.
* The optional extra columns after the coordinates are the mbfit atom label and the connectivity of the atom.

Test sets contain 200 structures, except `CONH` (199), `CH3CONHCH` (181), `CONHCHCH3` (92) and `CH3CH2`, `CHCH2CH3`,
`CHCHCH2` (500 each).
Training sets contain between 11 358 and 57 121 structures.

## ramachandran

Capped dipeptides Ace-X-NMe for X = GLY ALA VAL CYS LEU ILE MET TRP PHE PRO SER THR TYR ASN GLN HIS LYS ARG ASP GLU.
ASP and GLU are the anions (charge -1), LYS and ARG the cations (+1), HIS is neutral (epsilon tautomer), PRO is trans.

Every dipeptide has four folders, one per method:

| folder | method |
|---|---|
| `ccsdt` | DLPNO-CCSD(T)/aug-cc-pVTZ single points (reference) |
| `mbnrg` | MB-nrg |
| `ff14sb` | AMBER ff14SB |
| `ff19sb` | AMBER ff19SB |

Each `<RES>_<method>.xyz` is a multi-frame xyz file with one frame per (phi, psi) point; the geometries (constrained
phi/psi scans on a 10 degree grid from -180 to 170) are the same in the four files of a dipeptide, and the frame order is
the same. The comment line of each frame is

```
phi=<phi, degrees> psi=<psi, degrees> E_rel_kcal=<relative energy> E_abs_kcal=<absolute energy>
```

* `E_rel_kcal`: energy minus the lowest energy among the frames of that file, so the lowest frame of every method is 0.
  Use this column to compare methods.
* `E_abs_kcal`: energy of the method itself. Absolute energies of different methods have different zeros and cannot be
  compared. For the `ccsdt` files of PHE, LEU, LYS, ARG and GLU only relative energies exist, and the value is `NA`.
* The grid has 36 x 36 = 1296 points. Where a frame at the off-grid global minimum is present it is the first frame
  (1297 frames). Some scans are incomplete (see `ramachandran/index.csv` for the number of frames of every dipeptide):
  PRO covers phi = -100 to -40 only (253 frames); ARG has 1284 frames, GLU 1293 and VAL 1238 frames with a CCSD(T) energy
  (the `mbnrg`, `ff14sb` and `ff19sb` files of VAL contain all 1296 frames).

`ramachandran/index.csv` columns: `dipeptide`; `n_frames_models` (frames in the `mbnrg`, `ff14sb`, `ff19sb` files);
`n_frames_ccsdt`; `ccsdt_absolute` (whether `E_abs_kcal` of the reference is given).
