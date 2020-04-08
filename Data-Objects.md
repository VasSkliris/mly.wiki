One of the core goals of this package is to organise data into datasets that are going to train or test an ML algorithm. The building block of these datasets is called **DataPod**.

# DataPod

DataPod is an object to concentrate all the information of a data.
instance. The reason for their creation is to encapsulate all the useful
attributes a machine learning algorithm will need. They are mutable and easy 
to modify.

### Attributes

* **strain:** The main attribute of a DataPod is the **strain**, which is the main numerical data. It can have any shape although usually we expect timeseries related shapes. Data can be a numerical list, numpy array or gwpy TimeSeries. Every input is converted into a numpy.ndarray object and it is checked for inf or nan values.

* **fs _(optional)_:** The sample frequency has to be declared when we have a timeseries so that the duration of the data
can be inferred. If the data are not timeseries it is ignored.

* **gps _(optional)_:** GPS time is a useful information in the case of real data. If not specified it is set to zero.

* **labels _(optional)_:** If the data are going to be used for a machine learning algorithm, labels are mandatory. Pods have a dictionary structure for labels regarding the information they hold. The default label is ```'type'``` usually referring to noise, signal, cbc etc. If not defined it gets the value ```{'type':'UNDEFINED'}```.

* **detectors _(optional)_:** When data are related to detectors we can declare them in the same order as they are present in the data. If they are not defined the pod will assign N undefined detectors ```'U'```, where N is the smallest dimension of the data. To declare them you can use a list or a string with any of the following characters ```H,L,V,K,I,U```.

* **duration _(optional)_:** If the dimensionality of the data is 1 or 2 duration will be assumed from fs, if not it is a mandatory parameter.

* **metadata _(optional)_:** A dictionary like labels that is used just for extra information.

### Arithmetic operations

All dataPod objects can perform all the basic numerical operations. Adding a number it will add it all elements. Adding an array will make element wise addition given that the shapes of the arrays are the same. All other operations follow the same rules.

### Methods

* ```save(name=None)```

   You can save the dataPod by using the save method. 

   * ```name``` is a string that can be the complete path name for the set to be saved. If name is not given, a random name will be generated and the dataset will be saved in the current directory.

* ```load(filename)```

   Load an already saved DataPod object and assign it to a variable.

   * ```filename``` is the full path of the dataSet file.

* ```plot()```

   This method returns a plot of the data colour coded based on the detectors.


# DataSet

DataSet objects are a collection of dataPods and also include operation to filter out parts of them, reshaping and inserting them in trainings and keeping information about these collectives.

### Atributes

* **dataPods _(optional)_:** The core of the dataset is a list of dataPod objects. A dataSet can be declared empty so dataPods do not need to be declared.

* **name _(optional)_:** A name for the dataSet.

### Methods

To declare a dataSet object you can put dataPod objects in a list, then you can add more dataPods or another DataSet. There is the option of declaring a dataSet by filtering some pods from another DataSet. Finally and most importantly you can generate dataSet by giving arguments related to what do you want to generate.

* ```save(name=None)```

   You can save the dataSet by using the save method. 

   * ```name``` is a string that can be the complete path name for the set to be saved. If name is not given, a random name will be generated and the dataset will be saved in the current directory.

* ```load(filename)```

   Load an already saved DataSet object and assign it to a variable.

   * ```filename``` is the full path of the dataSet file.

* ```add(newData)```

   With the add method you can add to a preexisting dataSet object new dataPods or another dataSet object.

   * ```newData``` can be a dataSet object, a dataPod or a list of dataPods.

   _Use example_:
```python
         set1 = DataSet()
         set2 = DataSet([<pod1>,<pod2>,<pod3>])

         set1.add(set2)     # adding another dataSet
         set1.add(<pod3>)   # adding another dataPod      
```

* ```fusion(elements, sizes=None, save=None)```

   The fusion method collects dataSet objects and makes them a single dataSet. Furthermore it can sample the dataSets up to a specific desired amount. Finally it can save these in a new dataSet if asked.

   * ```elements``` is the list of the dataSets to be fused. The list can be dataSet objects already declared or the most common case the can be a list of file paths of the already saved DataSets.

   * ```sizes``` is an optional attribute to indicate how many instances you want from the dataSet you want to use in the fusion. If left empty it will load the whole dataSet. If you want to use part of only one dataSet you have to define the sizes of the others too. The list of sizes must be have the same size as the element list.

   * ```save``` is an optional attribute that indicates if the fused dataSet will also be saved. If you want to save the dataSet after fusion you have to give a file path in string form.

   _Use example_:
```python
        # Declaring a dataset fuses elements from two other dataSets, 1000 from the first and 2000 from the other.
        myset = DataSet.fusion(['myfile/set1.pkl','myfile/set2.pkl'] , [1000,2000])

```

