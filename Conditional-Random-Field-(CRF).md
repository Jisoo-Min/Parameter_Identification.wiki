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
Your Dataset should meet the following conditions.
1. Dataset is a __json file__, which is a __list of list__. <br>
2. Label follows [__IOB representation__](https://en.wikipedia.org/wiki/Inside–outside–beginning_(tagging)), in other words, label should start with 'I', 'B' or just 'O'.

You can see [the example](https://github.com/jiisoo/Parameter-Identification/blob/master/CRF/input_file_example.json) of our input_file.

1. we labeled 307 sentences (by using our [labeling Tool](나중에ㅎ))
```
len(input_file) 
>>> 307
```

2. each list in input_file is a __list of labeled tokens__ as below.
```
input_file[0]
>>> [['Given', 'O'],
 ['an', 'O'],
 ['array', 'B-param'],
 ['of', 'I-param'],
 ['scores,', 'I-param'],
 ['return', 'O'],
 ['true', 'O'],
 ['if', 'O'],
 ['each', 'O'],
 ['score', 'O'],
 ['is', 'O'],
 ['equal', 'O'],
 ['or', 'O'],
 ['greater', 'O'],
 ['than', 'O'],
 ['the', 'O'],
 ['one', 'O'],
 ['before.', 'O'],
 ['The', 'O'],
 ['array', 'B-param'],
 ['will', 'O'],
 ['be', 'O'],
 ['length', 'O'],
 ['2', 'O'],
 ['or', 'O'],
 ['more.', 'O']]
```

# How to execute code

Our CRF code is [here.](https://github.com/jiisoo/Parameter-Identification/blob/master/CRF) <br>
(reference : [albertauyeung/python-crf-named-entity-recognition](https://github.com/albertauyeung/python-crf-named-entity-recognition))

## [CRF_train.py](https://github.com/jiisoo/Parameter-Identification/blob/master/CRF/CRF_train.py)

__command__ 

```python3 CRF_train.py [input_file.json] [output_model]```

1. [input_file.json]
    * Name of labeled dataset.
2. [output_model]
    * Trained CRF model will be saved by this name.

__What it does__

1. Train CRF model with ```input_file.json```.
2. Save the model, named as ```output_model.crf```.
3. Print evaluation.

## [CRF_train.py](https://github.com/jiisoo/Parameter-Identification/blob/master/CRF/CRF_predict.py)

__command__ 

```python3 CRF_predict.py [CRF_model]```

1. [CRF_model]
    * enter the name of CRF model you trained

__What it does__

1. Enter the sentence which you want to extract chunks from.
2. Using CRF_model you entered, it predicts labels and return the chunks based on that labels.