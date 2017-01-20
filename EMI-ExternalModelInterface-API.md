The abstract interactions between the host and external science models, regardless of model, are:

* Initialization
    * EMI_Model_Populate_L2E_List - data external model needs from the host
    * EMI_Model_Populate_E2L_List - data external model provides to the host

    * Read parameters, surface datasets
        * EMI_Model_Register_Parameters
        * EMI_Model_Receive_Parameters


* Read restart initial conditions
    * EMI_Model_Popelate_Restart_List - list off external model arrays that need to be added to the restart file
    

* Output history
    * EMI_Model_Populate_History_list - list of variables external model wants added to the history file

* Evaluate science: for a specified state and flux, calculate new state and flux
    * EMI_Model_Solve


```FORTRAN
type, abstract :: 

contains
  procedure, public :: 
end type
```
