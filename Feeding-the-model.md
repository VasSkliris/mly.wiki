Previously when were learning how [generate datasets](https://github.com/VasSkliris/mly/wiki/Generating-Datasets) it was stated that different types of data are saved all together. Datasets are made and saved independently to give the user the ability to combine them or use just fractions of them. There are many tools to be used with the data and the networks witch are all in ```mly.mlTools ``` directory.

### Calling the data you want to train with

After you have your model ready for training you have prepare the data to train it. Fortunately for you data generator functions are already saving the data in a format that will save you the trouble of finding the right shape for them. All ```.mat``` files are a dictionary with the following keys:
 * ['data']
 * ['labels']