One of the core goals of this package is to organise data into datasets that are going to train or test an ML algorithm. The building block of these datasets is called **DataPod**.

# DataPod

DataPod is an object to concentrate all the information of a data.
instance. The reason for their creation is to encapsulate all the useful
attributes a machine learning algorithm will need. They are mutable and easy 
to modify.

## Attributes

### strain 

The main attribute of a DataPod is the **strain**, which is the main numerical data. It can have any shape although usually we expect timeseries related shapes. Data can be a numerical list, numpy array or gwpy TimeSeries. Every input is converted into a numpy.ndarray object and it is checked for inf or nan values.

### fs _(optional)_

The sample frequency has to be declared when we have a timeseries so that the duration of the data
can be inferred. If the data are not timeseries it is ignored.

### gps _(optional)_

GPS time is a useful information in the case of real data. If not specified it is set to zero.

### labels _(optional)_

If the data are going to be used for a machine learning algorithm, labels are mandatory. Pods have a dictionary
structure for labels regarding the information they hold. The default label is ```'type'``` usually referring to noise, signal, cbc etc. If not defined it gets the value ```{'type':'UNDEFINED'}```.

### detectors _(optional)_

When data are related to detectors we can declare them in the same order as they are present in the data. If they are not defined the pod will assign N undefined detectors ```'U'```, where N is the smallest dimension of the data.
