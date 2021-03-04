# Images Classification ![Statut](https://img.shields.io/badge/-on_going-yellow)

*Convolutional Neural Networks (CNN) and Transfer Learning for Heritage Images Classification* 

**Keywords**: image classification

**Approaches**: convolutional neural networks, transfert learning

**Tools**: IBM Watson Studio, Google Cloud AutoML, Google Colab, Tensorflow, Python, IIIF


***

This recipe exposes an image classification scenario, aiming to deduce the technique or function of heritage images (picture, drawing, map...) using a Convolutional Neural Networks pretrained model (i.e. a supervised approach with transfer learning). We leverage the classification ability of these  models, trained to detect objects,  to use them on our documents classification scenario.

![image classification principle](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/cnn.jpg)

This recipe may have various library use cases, particularly for cataloguing and information retrieval systems.  

_This recipe is based on [BnF materials](https://github.com/altomator/Introduction_to_Deep_Learning)_

## Goals

This recipes includes a basic introduction to neural networks and deep learning (formal neuron model, neural networks, convolutional neural networks, transfer learning) and a hands-on session:
1.  Creation of an images dataset for training
2.  Training of a classification model with commercial AI platforms or open source IA frameworks
3.  Application of the model to the heritage images to be classified

_The [IIIF](https://iiif.io/) standard API is used to extract images from digital repositories, but raw files may also be processed._ 

## Educational resources

### Introduction to the core technology used
For the theory, see this [github](https://github.com/altomator/Introduction_to_Deep_Learning) for a 45 mn introduction course
(FR and EN versions, [direct link](https://github.com/altomator/Introduction_to_Deep_Learning/tree/master/ppt)).

### Implementation notes

**Plan**

A. Images classification using AI SaaS platforms: IBM Watson, Google Cloud AutoML

B. Images classification using AI frameworks: TensorFlow


***

#### A. Images classification using AI SaaS platforms
_Prerequisites: IBM Watson Studio account or Google Cloud AutoML account (see the setup [documents](https://github.com/altomator/Introduction_to_Deep_Learning/blob/master/ppt/), FR and EN versions)_

##### 1. Use case definition: choice of the source images and the model classes

A four classes scenario dataset (picture/drawing/map/noise) can be downloaded [here](https://github.com/altomator/Introduction_to_Deep_Learning/tree/master/images), but it's up to you to build your own use case.


The dataset illustrates this scenario:
* filtering of "noisy" illustrations (blank pages, text pages)
* illustrations classification in 3 categories (picture, drawing, map)

![noise](https://gallica.bnf.fr/ark:/12148/btv1b10527567k/f2.thumbnail)
![picture](https://camo.githubusercontent.com/2c9753fb99f1e977095bfab6c619887abfaefc30/68747470733a2f2f67616c6c6963612e626e662e66722f61726b3a2f31323134382f62747631623533303836393636622f66312f2e7468756d626e61696c)
![drawing](https://camo.githubusercontent.com/53b518efdf4d7836448392c20f34e07cf8ed9394/68747470733a2f2f67616c6c6963612e626e662e66722f61726b3a2f31323134382f62747631623130323230313334372f66312f2e7468756d626e61696c)
![map](https://camo.githubusercontent.com/bd4abe2739cd5241ad5596c492b2dc284cb9f6c8/68747470733a2f2f67616c6c6963612e626e662e66722f61726b3a2f31323134382f62747631623532353034303433712f66312f2e7468756d626e61696c)


##### 2. Choice of the SaaS platform
IBM Watson Studio and Google Cloud AutoML have been tested and this [howto](https://github.com/altomator/Introduction_to_Deep_Learning/blob/master/ppt/setup_Watson-AutoML_EN.docx) documents the setup of a new user account and the creation of a visual recognition project for both platforms. 

The following steps suppose you are using Watson Studio, but the Google AutoML case is very similar.
_This howto is also documented in a [presentation](https://github.com/altomator/Introduction_to_Deep_Learning/blob/master/ppt) (FR and EN versions)._

##### 3. Creation of a Watson Studio Visual Recognition project 

Once Watson Studio web app is launched, choose the "Classify Images" custom model to create your new classification project, as described in the howto.

![Classify images model](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/WS-0.png)


##### 4. Downloading the training dataset 
Now, you can download your images dataset, each class being a .zip archive.

![image classification principle](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/WS-1.png)

Classes can be renamed, their content may be updated.


##### 5. Training of the model
When all the classes are ingested, the training process can start ("Train Model" button).

![Training process](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/WS-2.png)

##### 5. Test of the classification model

_On the Watson platform_

Local images can be droped on the test page to launch an inference and test the performance model.
Watson studio outputs the confidence scores for all the model's classes.

![Testing the model](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/WS-3b.png)

At this point, the model could be deployed using SDKs or APIs. The next section demonstrates the API case.

_Outside the platform, using API and code_

Before implementing the model in your code, you need to obtain two pieces of information: the Watson API key and the model ID.

1. Watson API key

This information is available in your [resources list](https://cloud.ibm.com/resources), under the Services category.

![Access to the API key](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/WS-services.jpg)

After choosing the right service, the API key can then be copied/pasted in your code or downloaded.

2. Model ID

The IBM Watson model ID can be found on your project page, under the Assets tab. 

![Access to the model ID](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/WS-assets.png)


You can now use the Watson REST APIs or the corresponding SDKs to develop applications that interact with the service. 

* **curl commands**

These two basic curl command lines show a way to interact with the API in a very simple way.
Open a Terminal window and type this command, taking care to replace the fields your_api_key and your_model_ID with the values you just got.

_To classify an image through its URL_:  

`> curl -u "apikey:your_api_key" "https://gateway.watsonplatform.net/visual-recognition/api/v3/classify?url=your_URL&version=2018-03-19& classifier_ids=your_model_ID"
`
![Access to the model ID](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/WS-curl.png)

This example displays the classification result of a [Gallica IIIF](https://gallica.bnf.fr/iiif/ark:/12148/btv1b103365619/f16/121,108,1579,2205/500,/0/native.jpg
) image:  
* infered class = "photo" 
* confidence score = 0,843

_To classify a local image_:

`> curl -X POST -u "apikey:your_api_key" –F "images_file=@file_path" -F "classifier_ids=your_model_ID""https://gateway.watsonplatform.net/visual-recognition/api/v3/classify?version=2018-03-19"
`


* **Python script**

The very same curl commands may be integrated in an application script similar to [this one](https://github.com/altomator/Introduction_to_Deep_Learning/blob/master/binder/classify-img-with-iiif-and-watson.py), which  extract some document metadata thanks to the digital library APIs ([Gallica](http://api.bnf.fr/)), then extracts the images from the DLs repositories (Gallica and the [Welcome Collection](https://wellcomecollection.org/)) using the [IIIF Image](https://iiif.io/api/image/3.0/) protocol, and finally calls a Watson model to classify the illustrations. 

The script makes a heavy use of a [Python wrapper for the Gallica APIs](https://github.com/ian-nai/PyGallica), which make easier to integrate the Gallica APIs in your code.

_Mind to insert your Watson API key and Model ID!_

A final step consists in the performances evaluation of the model, using sklearn and matplotlib.
![Confusion matrix](https://github.com/altomator/Introduction_to_Deep_Learning/blob/master/images/confusion_matrix.png)

This associated [Jupyter notebook](https://github.com/altomator/Introduction_to_Deep_Learning/blob/master/binder/classify-img-with-iiif-and-watson.ipynb) demonstrates the whole process and allows you to play with the code and to call your personal Watson models on your images. (To learn how to launch a Jupyter notebook, look at this [documentation](https://jupyter-notebook-beginner-guide.readthedocs.io/en/latest/what_is_jupyter.html).)

The notebook can be displayed with [nbviewer](https://nbviewer.jupyter.org/github/altomator/Introduction_to_Deep_Learning/blob/master/binder/classify-img-with-iiif-and-watson.ipynb). It can also be run in your browser with [Binder](https://mybinder.org/), without any installation burden: 
[![launch the notebook in Binder](https://camo.githubusercontent.com/483bae47a175c24dfbfc57390edd8b6982ac5fb3/68747470733a2f2f6d7962696e6465722e6f72672f62616467655f6c6f676f2e737667)](https://mybinder.org/v2/gh/altomator/Introduction_to_Deep_Learning/master)

After a few minutes, Binder is displayed in your browser. You must see this page:

![Binder is launched](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/WS-binder-1.jpg)

Click on the "binder" folder and then on the classify-img-with-iiif-and-watson.ipynb notebook. The notebook opens in a new browser window and you may want to run it, step by step (Shift-Return keys):

![The notebook is running](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/WS-binder-2.jpg)



***

#### B. Images classification using AI frameworks
_Prerequisites: basic scripting and command line skills (Python scripts are used)_

##### Using command lines
An AI framework must be used: TensorFlow (Google), PyTorch (Facebook), CNTK (Microsoft), Caffe2, Keras, etc. 

This implementation leverages the Inception-v3 model and applies a [transfert learning](https://www.tensorflow.org/tutorials/images/transfer_learning_with_hub) method: the Inception-v3 model last layer is retrained on the images ground truth dataset.

First, [TensorFlow](https://www.tensorflow.org/install?) must be installed (if you don't want to install TensorFlow, go to the next section).

Three Python [scripts](https://github.com/altomator/Introduction_to_Deep_Learning/tree/master/classify-with-Tensorflow) (within the Tensorflow framework) are used to train (and evaluate) a local model:
* split.py: the GT dataset is splitted in a training set (e.g. 2/3) and an evaluation set (1/3). The GT local dataset directory and the training/evaluation ratio must be defined in the script.
* retrain.py: the training set is used to train the last layer of the Inception-v3 model. The training dataset path and the generated model path must be defined. The [Inception model](http://download.tensorflow.org/models/image/imagenet/inception-2015-12-05.tgz) is downloaded from the retrain.py script.
* label_image.py: the evaluation set is labeled by the model. The model path and the input images path must be defined.

To classify a set of images and output the results in a CSV file:

`>python3 label_image.py > out.csv`

Running the script outputs a line per classified image:

`bd   carte dessin filtrecouv filtretxt gravure photo foundClass realClass success imgTest `

`0.01 0.00  0.96   0.00       0.00      0.03    0.00  drawing    OUT_img   0    btv1b10100491m-1-1.jpg `

`0.09 0.10  0.34   0.03       0.01      0.40    0.03  engraving  OUT_img   0    btv1b10100495d-1-1.jpg `
... 

Each line describes the best classified class (according to its probability) and also the probability for all the other classes.

##### Using Google Colab 

to do

## Other resources 

* [IBM Watson](https://cloud.ibm.com/docs/services/assistant?topic=assistant-getting-started#getting-started) documentation
* [Google AutoML](https://cloud.google.com/vision/automl/docs) documentation
* [Google AutoML for beginners](https://cloud.google.com/vision/automl/docs/beginners-guide?hl=en)
* Convolutional neural networks:
  * https://towardsdatascience.com/simple-introduction-to-convolutional-neural-networks-cdf8d3077bac (EN)
  * https://www.supinfo.com/articles/single/8037-deep-learning-reseau-convolution (FR)
  * [Practical Deep Learning for Coders (fast.ai), chapters 12-13](https://course.fast.ai)

## Implementations
* [Library of Congress Newspaper Navigator](https://github.com/LibraryOfCongress/newspaper-navigator)
* [BnF GallicaPix](https://github.com/altomator/Image_Retrieval)
* [New Functionality for Digital Libraries: Enhancing discoverability at the
National Diet Library](http://library.ifla.org/2537/1/114-satomi-en.pdf)
