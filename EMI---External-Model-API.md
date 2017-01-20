The abstract interactions between the host and external science models, independent of the host or external model. 

* Initialization
    * Init - basic initialization of the external model
    * EMI_Model_Populate_L2E_List - data external model needs from the host
    * EMI_Model_Populate_E2L_List - data external model provides to the host

    * Read parameters, surface datasets
        * EMI_Model_Register_Parameters - request grid independent parameters that the model needs from the host
        * EMI_Model_Receive_Parameters - receive grid independent parameters
        * EMI_Model_Register_SurfaceData - request grid dependent parameters from the host
        * EMI_Model_Receive_SurfaceData - receive grid dependent parameters from the host


* Read restart initial conditions
    * EMI_Model_Populate_Restart_List - list of external model arrays that need to be added to the restart file

* Output history
    * EMI_Model_Populate_History_list - list of variables external model wants added to the history file

* Evaluate science: for a specified state and flux, calculate new state and flux
    * EMI_Model_Solve

In general, unless the algorithm can leverage parallelization, science models should be written as thread safe serial libraries. For embarrassingly parallel tasks, the host models have knowledge of the MPI and threading layouts, and can easily leverage them as appropriate. This frees the science model developers from having to deal with the extra maintenance cost parallel code.

In general, science model should not be doing their own I/O. If the science algorithm is serial, it doesn't make sense to add the burden of parallel code just for I/O. Incorrectly implemented parallel I/O can cause huge maintenance and performance problems. External science models that are written as parallel applications by expert developers, e.g. PFLOTRAN, are the exception.

Follow the existing prototypes, but move code into classes:
```FORTRAN
module ExternalModelInterfaceBase
    type, abstract :: ExternalModelInterfaceBaseClass

    contains
        procedure, public :: Init => EMI_Model_Init
        procedure, public :: Populate_Restart_List => EMI_Model_Populate_Restart_List
        procedure, public :: Populate_L2E_List => EMI_Model_Populate_L2E_List
  
    end type
end module ExternalModelInterfaceBase
```

```FORTRAN
module ExternalModelInterfaceFates
    type, extends(ExternalModelInterfaceBaseClass) :: ExternalModelInterfaceFatesClass

    contains
        procedure, public :: Init => EMI_Fates_Init
        procedure, public :: Populate_Restart_List => EMI_FATES_Populate_Restart_List
        procedure, public :: Populate_L2E_List => EMI_FATES_Populate_L2E_List
  
    end type
end module ExternalModelInterfaceFates

```
