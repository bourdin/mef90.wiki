Boundary conditions are handled using PETSc constraints. As such, constrained degrees of freedom are eliminated from `Global` but not from `Local` vectors. In ride to perform IO operations, we must add back the constrained dof and renumber / redistribute the vectors so that the ordering matches that of the input file and the distribution allows load-balance parallel IO.


In [`MEF90/m_MEF90_DMPlex.F90`](https://github.com/bourdin/mef90/MEF90/m_MEF90_DMPlex.F90)

   * [`MEF90VecCopySF`](MEF90VecCopySF)
   * [`MEF90IOSFCreate`](MEF90IOSFCreate)
   * [`MEF90BoundaryIOSFCreate`](MEF90BoundaryIOSFCreate)
   * [`MEF90ConstraintSFCreate`](MEF90ConstraintSFCreate)
   * [`MEF90VecSetValuesFromOptions`](MEF90VecSetValuesFromOptions)
   * [`MEF90VecSetBCValuesFromOptions`](MEF90VecSetBCValuesFromOptions)


   * [`MEF90VecGlobalToLocalConstraint`](MEF90VecGlobalToLocalConstraint)
   * [`MEF90VecCreateIO`](MEF90VecCreateIO)
   * [`CreateNaturalToIOSF_Private`](CreateNaturalToIOSF_Private)
   * [`CreateLocalToCGlobalSF_Private`](CreateLocalToCGlobalSF_Private)
   * [`CreateCGlobalToLocalSF_Private`](CreateCGlobalToLocalSF_Private)
   * [`CreateSideSF_Private`](CreateSideSF_Private)

