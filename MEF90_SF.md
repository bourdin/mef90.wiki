## Rationale
Boundary conditions are handled using PETSc constraints. As such, constrained degrees of freedom are eliminated from `Global` but not from `Local` vectors. In order to perform IO operations, we must add back the constrained dof and renumber / redistribute the vectors so that the ordering matches that of the input file and the distribution allows load-balance parallel IO.

## views into a vector:
   * `local`: Petsc local vector with constraints (non-collective)
   * `global`: Petsc global vector without constraints (collective)
   * `cglobal`: Petsc global vector *with* constraints (collective)
   * `natural`: `cglobal` reordered in the initial DM ordering (collective, all values on processor 0)
   * `IO`: `natural` load-balanced (collective)

`cglobal` and `natural` vectors are internal only. `IO` is only needed in order to implement new file formats

## `SF`
   see for instance `m_DefMechCtx.F90`:
   * `XXXToIOSF`,`IOToXXXSF`: `local` -> `IO` using [`MEF90VecCopySF`](MEF90VecCopySF)
   * `boundaryToXXXSF`: used to copy constrained values between `local` vectors using [`MEF90VecCopySF`](MEF90VecCopySF)

##  SF Functions
In [`MEF90/m_MEF90_DMPlex.F90`](https://github.com/bourdin/mef90/MEF90/m_MEF90_DMPlex.F90)

### `SF` creation
   * `MEF90IOSFCreate`: Create the `SF` to move data from a `local` vector onto an `IO` vector saved as nodal or zonal values over the whole domain. 
   * `MEF90FaceSetIOSFCreate`: Create the `SF` to move data from a `local` vector onto an `IO` vector saved as zonal values over all face sets. 
   * `MEF90ConstraintSFCreate`: Create the `SF` to move data at constrained degrees of freedom between two `local` vectors
   * `CreateNaturalToIOSF_Private`: create a SF used to broadcast from a `natural` to an `IO` vector (generalization of `VecScatterToZero` using `SF` and respecting block size
   * `CreateLocalToCGlobalSF_Private`: Create the `local` to `cglobal` SF
   * `CreateCGlobalToLocalSF_Private`: Create the SF to broadcast from `cglobal` to `local`
   * `CreateSideSF_Private`: equivalent of a natural ordering of sides in exodus side sets

## Broadcast operations using `SF`
   * `MEF90VecCopySF: wraps calls to `VecGetArray`, `SFBroadcast`, and `VecRestoreArray`. Can be used to copy the constrained values from one `local` vector into another `local` vector or to copy values from a `local` vector into an `IO` vector.
   * [`MEF90VecGlobalToLocalConstraint`](MEF90VecGlobalToLocalConstraint)
   * [`MEF90VecCreateIO`](MEF90VecCreateIO)

Other functions:
   * [`MEF90VecSetValuesFromOptions`](MEF90VecSetValuesFromOptions)
   * [`MEF90VecSetBCValuesFromOptions`](MEF90VecSetBCValuesFromOptions)
