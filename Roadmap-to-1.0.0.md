* Move to GitLab?
* `vDef`:
   * QuasiNewton as previously implemented
   * Quasi-Newton using PETSc QN method and adjoint state for damage
   * Try `TAO` for damage solver
   * add back crack pressure, cohesive energy
* port `ThermoElastoPlasticity`
* port `vDefP`, `vDefBT`, `vDefHF`, `vDefUpa`
* Update [INSTALL.md](INSTALL.md)
* Update Documentation
* Update all tests and output
* rebuild containers

## After 1.0.0:
* Rewrite `m_MEF90_LinAlg.F90` to use stash and pointers
