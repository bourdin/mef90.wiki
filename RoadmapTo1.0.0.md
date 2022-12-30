* Move to GitLab?
* `vDef`:
   * QuasiNewton as previously implemented
   * Quasi-Newton using PETSc QN method and adjoint state for damage
* port `ThermoElastoPlasticity`
* port `vDefP`, `vDefBT`, `vDefHF`, `vDefUpa`
* Rewrite `m_MEF90_LinAlg.F90` to use stash and pointers
* Update [INSTALL.md](INSTALL.md)
* Update Documentation, move to wiki