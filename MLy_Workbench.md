This package depends a lot on the right files being at the right position and sometimes with the right name. To make that easier for the user I introduced MLy_Workbench filesystem which is just a preset of empty files in which I ask the user to work in. If you try to work outside of it, there might be path errors. To start working with mly you should go to a desired directory open a python shell and type:
```
from mly import CreateMLyWorkbench()
CreateMLyWorkbench()
```
This will create a file called **MLy_Workbench**. The structure of that file will be as shown bellow:

**MLy_Workbench**
- datasets  
  - burst  
  - cbc  
  - noise  
    - optimal
    - real
    - sudo_real  
- injections
  - bursts
  - cbcs
- ligo_data
  - 2048 (or any other sample frequency you want)
- trainings

`datasets` have all the datasets that you will use to train networks.  
`injections` has all the injection files ready to used for generation of datasets.  
`ligo_data` included real ligo data that you will use for generation of datases or false alarm testing of the networks.  
`trainings` is a directory that will include the subdirectories of all the networks you create and train. It is suggested to the user to create different directory for each network.