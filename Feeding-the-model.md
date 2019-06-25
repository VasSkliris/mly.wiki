Previously when were learning how [generate datasets](https://github.com/VasSkliris/mly/wiki/Generating-Datasets) it was stated that different types of data are saved all together. Datasets are made and saved independently to give the user the ability to combine them or use just fractions of them. There are many tools to be used with the data and the networks witch are all in ```mly.mlTools ``` directory.

### Calling the data you want to train with

After you have your model ready for training you have prepare the data to train it. Fortunately for you data generator functions are already saving the data in a format that will save you the trouble of finding the right shape for them. All ```.mat``` files are a dictionary with the keys and shapes:
```
data_mat_file['data']   --> (N, lenght, NumberOfDetectors)
data_mat_file['labels]  --> (N, NumberOfLabels)
```
Every `.mat` file consists from data of the same label. To combine datasets you have to use the `data_fusion` function.

```python
data_fusion(names     
            ,sizes=None
            ,save=False
            ,data_source_file = null_path+'/datasets/'):
```

 * `names`: The only mandatory input, witch has to be a list with the paths of the dataset files to be merged. The origin of the paths is the datasets directory (it can be changed by changing `data_source_file`). 
 * `sizes`: If this is `None` it will just merge the datasets. If not it has to be a list o integers representing the sizes you want from each dataset. In that case the length of that list has to be the same with `names`.
 * `save`: False if you don't want to save the merged datasets and True in the rare occasions where you might want to save it.


Finally it returns two variables, one is the data and the other the labels. Those two variables can be the input of the training function as you will see below.


For now everything works for two labels (v0.0.20).