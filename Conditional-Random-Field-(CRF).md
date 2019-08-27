# Conditional Random Field (CRF) 

* First Proposal : [Lafferty et al.](http://repository.upenn.edu/cgi/viewcontent.cgi?article=1162&context=cis_papers)
* CRF is a Type of __probabilistic graphical model__.
* It can be used for __sequential labeling__, which is needed for __Slot Filling__.

# Requirements

To run our code, you need those libraries installed
* pycrfsuite
* sklearn
* numpy
* nltk

# Dataset

Prepare __labeled dataset__ as an input to train CRF model. <br>
It should be a __json file__, which is a __list of list__. <br>
You can see [the example](https://github.com/jiisoo/Parameter-Identification/blob/master/CRF/input_file_example.json) of our input_file.

1. we labeled 307 sentences (by using our [labeling Tool](나중에ㅎ))
```
len(input_file) 
>>> 307
```

2. each list in input_file is a __list of labeled tokens__ as below.
```
input_file[0]
>>> [['Given', 'X'],
 ['an', 'X'],
 ['array', 'B-param'],
 ['of', 'I-param'],
 ['scores,', 'I-param'],
 ['return', 'X'],
 ['true', 'X'],
 ['if', 'X'],
 ['each', 'X'],
 ['score', 'X'],
 ['is', 'X'],
 ['equal', 'X'],
 ['or', 'X'],
 ['greater', 'X'],
 ['than', 'X'],
 ['the', 'X'],
 ['one', 'X'],
 ['before.', 'X'],
 ['The', 'X'],
 ['array', 'B-param'],
 ['will', 'X'],
 ['be', 'X'],
 ['length', 'X'],
 ['2', 'X'],
 ['or', 'X'],
 ['more.', 'X']]
```

# How to execute code

Our CRF code is [here](https://github.com/jiisoo/Parameter-Identification/blob/master/CRF/CRF_train.py) <br>
(reference : [albertauyeung/python-crf-named-entity-recognition](https://github.com/albertauyeung/python-crf-named-entity-recognition))

## CRF_train.py

__command__ 

```python3 CRF_train.py [input_file.json] [output_model]```

1. [input_file]
    * Name of labeled dataset. (json file)
2. [output_model]
    * trained CRF model will be saved by this name.

__What it does__

1. Train CRF model with ```input_file.json```.
2. Save the model, named as ```output_model.crf```.
3. Print evaluation.