# Page segmentation ![Statut](https://img.shields.io/badge/-on_going-yellow)

*Detecting text and images on heritage documents* 

**Keywords**: page segmentation, document layout analysis, text line detection

**Approaches**: convolutional neural networks, synthetic data 

**Tools**: docExtractor, dhSegment


***


![Example](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/docExtractor.jpg)

## Goals

Page segmentation is the process by which a digital image of a document page is divided into columns and blocks which are then classified as illustrations, text, tables, etc.

Extraction of illustrations and text allows information retrieval scenarii, document analysis for digital humanities objectives, etc. 


## Educational resources

### docExtractor

docExtractor is a generic approach for extracting visual elements such as text lines or illustrations from
historical documents. It can be used as an off the shelf system or fine-tuned on specific dataset. 
It relies on a fast generator of rich synthetic documents for the training and a fully convolutional network for the extraction. 
See this [github](https://enherit.enpc.fr/docextractor/). 

[EnHerit (Enhancing Heritage Image Databases)](https://anr.fr/Project-ANR-17-CE23-0008) project, ANR (2018-2022), LIGM Laboratoire d'Informatique Gaspard-Monge, France

### dhSegment

dhSegment is a tool for Historical Document Processing. Its generic approach allows to segment regions and extract content from different type of documents. See this [github](https://github.com/dhlab-epfl/dhSegment). 

[DHLAB-EPFL](https://www.epfl.ch/labs/dhlab/), Switzerland

### OCR
All OCR engines incorporate pre-processing steps, one of which is segmentation (e.g. [Tesseract](all ocr incorporate pre-processing steps, one of which is segmentation)).

## Other resources

- [Probabilistic homogeneity for document image segmentation (TanLu, AnnDooms)](https://www.sciencedirect.com/science/article/pii/S0031320320303940)

- [Historical Book Analysis Competition (HBA)](http://hba.litislab.eu/), ICDAR 2019. [Dataset](https://api.bnf.fr/fr/hba-un-jeu-dimages-annotees-pour-lanalyse-de-la-structure-de-mise-en-page-douvrages-anciens) on api.bnf.fr.

## Implementations
* [Library of Congress Newspaper Navigator](https://github.com/LibraryOfCongress/newspaper-navigator)
* [National Diet Library: New Functionality for Digital Libraries: Enhancing discoverability](http://library.ifla.org/2537/1/114-satomi-en.pdf)
