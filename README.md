# Minimax grid of RI-RS RPA with the energy range rounded to powers of 1.1

Benchmark for the CP2K pull request that rounds the energy range [E_min, E_max] of the RPA minimax frequency grid outwards to powers of 1.1 (`src/gw_utils.F`, `setup_time_and_frequency_minimax_grid`, RPA only).

Test set: bulk Si (diamond structure, 2 atoms), PBE, 5x5x5 k-points, `&RI_RS_RPA` with 30 minimax points, E(a) scan with 21 lattice constants a = 0.990, 0.991, ..., 1.010 times a0. All 21 points are listed in `table_all_cases.txt`; none was left out.

- `inputs/`: the 21 CP2K inputs.
- `outputs_current_master/`: outputs of the current CP2K master.
- `outputs_this_PR/`: outputs with the pull request.
- `table_all_cases.txt`: grid range E_max/E_min as printed ("E-Range for minimax grid") and E_c^RPA ("RI-RPA energy") of both builds, and their difference.

Result: with the current master the grid range changes at every lattice constant (232.15 ... 184.60); with the pull request it takes four values (276.80, 251.64, 228.76, 207.97). E_c^RPA changes by at most 1.3e-10 Ha, which is the run-to-run noise of these calculations (summation order depends on the thread timing).

Note: four outputs of the pull request (a = 1.005, 1.006, 1.009, 1.010 a0) contain the final energies of two identical runs written to the same file; the table uses the first value and lists the second one. Both agree with the current master within 1.3e-10 Ha.

Calculations run on Otus (PC2 Paderborn), 4 MPI ranks x 2 OpenMP threads.
