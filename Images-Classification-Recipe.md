# Images Classification ![Statut](https://img.shields.io/badge/-on_going-yellow)

*Convolutional Neural Networks (CNN) and Transfer Learning for Heritage Images Classification* 

This recipe exposes an image classification scenario, aiming to deduce the technique or genre of images (picture, drawing, map...) using a Convolutional Neural Networks trained model (supervised approach with transfer learning).

![image classification principle](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/cnn.jpg)

This recipe may have various library use cases, particularly for cataloguing and information retrieval systems.  

_This recipe is based on [BnF materials](https://github.com/altomator/Introduction_to_Deep_Learning)_

## Goals

This recipes includes a basic introduction to neural networks and deep learning (formal neuron model, neural networks, convolutional neural networks, transfer learning) and a hands-on session:
1.  Creation of an images dataset for training
2.  Training of a classification model with commercial APIs or open source IA frameworks
3.  Application of the model to the heritage images to be classified

_The [IIIF](https://iiif.io/) standard API is leveraged to extract images from digital repositories, but raw files may also be used._ 

## Educational resources

### Introduction to the core technology used
For the theory, see the BnF [github](https://github.com/altomator/Introduction_to_Deep_Learning) for a 45 mn introduction course
(FR and EN versions, [direct link](https://github.com/altomator/Introduction_to_Deep_Learning/tree/master/ppt)).

### Implementation notes

#### A. Images classification using AI SaaS
_Prerequisites: IBM Watson Studio account or Google Cloud AutoML account (see the setup [documents](https://github.com/altomator/Introduction_to_Deep_Learning/blob/master/ppt/), FR and EN versions)_

##### 1. Use case definition: choice of the source images and the model classes

A four classes scenario dataset (picture/drawing/map/noise) can be downloaded [here](https://github.com/altomator/Introduction_to_Deep_Learning/tree/master/images), but it's up to you to build your own use case.

The dataset illustrates this scenario:
* filtering of "noisy" illustrations (blank pages, text pages)
* illustrations classification in 3 categories (picture, drawing, map)

##### 2. Choice of the SaaS platform
IBM Watson Studio and Google Cloud AutoML have been tested and this [howto](https://github.com/altomator/Introduction_to_Deep_Learning/blob/master/ppt/setup_Watson-AutoML_EN.docx) documents the setup of a new user account and the creation of a visual recognition project for both platforms. 

The following steps suppose you are using Watson Studio, but the Google AutoML case is very similar.
_This howto is also documented in a [presentation](https://github.com/altomator/Introduction_to_Deep_Learning/blob/master/ppt) (FR and EN versions)._

##### 3. Creation of a Watson Studio Visual Recognition project 

Once Watson Studio web app is launched, choose the "Classify Images" custom model to create your new classification project.

##### 4. Download of the training dataset 


##### 5. Training of the model

##### 5. Test of the classification model

_In the platform_

_Outside the platform, using code_



#### B. Images classification using AI frameworks
_Prerequisites: basic scripting and command line skills (Python scripts are used)_


## Other resources 

https://cloud.google.com/vision/automl/docs/beginners-guide?hl=en
...
