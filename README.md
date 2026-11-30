# OpenFOAM Run Dataset

Turning raw CFD solver output into a versioned, provenance-tracked dataset ready for ML surrogate training.

## Status (in progress)
- [x] OpenFOAM 14 airfoil case (airFoil2D, incompressible RANS, Spalart-Allmaras) run to convergence (313 iterations)
- [x] Lift/drag coefficients extracted with forceCoeffs post-processing (Cl 1.70, Cd 0.052 at ~8 deg inflow)
- [ ] Angle-of-attack sweep (0-12 deg)
- [ ] Parser: forces + residuals + solver config -> one table
- [ ] Per-run manifest: deterministic run ID, solver/version, mesh size, convergence flag, file hashes
- [ ] Quality checks and sanity plot (lift vs angle)

## Known limitations
Reference length/area set to 1, so coefficients are relative, not calibrated. Consistent across runs; to be rescaled once chord and span are confirmed.
