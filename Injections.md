 To create an injection go to the relative directory (cbc or burst) and create a new directory with a descriptive short name. Inside that create new directories with the names of the detectors you are going to use.

`cbc_example_00`
* `H`
* `L`
* `V`
* info.txt

When you create the injection you will probably have the projections of a signal to the detectors. Save the name of each projection with exactly the same name in each of the relative files. The reason for that is that when the generators function will look for a random injection, they will select a random injection name from the first file and they will look for the same name to the other files to create a multi detector dataset.