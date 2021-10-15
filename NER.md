# Named Entity Recognition ![Statut](https://img.shields.io/badge/-on_going-yellow)

*Locate and classify named entities mentioned in unstructured text into pre-defined categories (person names, organizations, locations, time expressions, quantities, etc.)* 

**Keywords**: NER

**Approaches**: rule-based, machine learning

**Tools**: Stanford NER, Corleone, AllenNLP, Spacy, flair, BERT

**Table of content**
- [Goals](#goals)
- [Tutorial](#tutorial)
- [Other resources](#other-resources)
- [Implementations](#Implementations)

***

![NER on newspapers](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/NER.jpg)

<sup>NER applied to a newspaper front page (*The New York Herald*, 1888). Source: retronews.fr</sup>
 


## Goals

Performing named entity recognition (NER) in natural language unstructured text or in the text within metadata is useful in a variety of use cases, from document management and knowledge organisation to information extraction and information retrieval.

The main tasks involve named entity recognition (identify a portion of text as an entity), categorisation (determine the nature of the entity, e.g. a person's name), disambiguation/linking (ascertain a person’s name in a
non ambiguous manner) and relation extraction (discover relations between named entities).

Real world applications of NER in libraries are:
- *information retrieval*: named entities used as a resource for information retrieval use cases in digital libraries 
- *population of knowledge bases*: enrichment of catalog records with named entities information; linking records between knowledge bases
- *cross-lingual document clustering*: documents mentioning the same entities are likely to be linked
- *summarization*: named entities are informational ’anchors’ helping to identify key elements of a text
- *anonymization*: removing named entities (particularly person's names) from documents
- *text analytics use case*: digital humanities, quantitative analysis, etc.


## Tutorial

Recognition and categorisation of named entities make use of morphological, lexical or contextual features through rules, gazetters and other linguistic resources. In real-life systems, these kind of clues are never totally reliable (in particular for historical materials) and statistical models are needed.

The following sections expose a variety of approaches and techniques for NER. This [survey](https://arxiv.org/abs/2109.11406) is a recent resource that is highly recommended reading.

### Introduction

Commercial AI or NLP platforms on-line demos can give a broad sense of what NER is when applied to heritage textual documents: 
- [Google Cloud Natural Language](https://cloud.google.com/natural-language?hl=en)
- [AllenNLP](https://demo.allennlp.org/named-entity-recognition/named-entity-recognition) (Python open source library)
- [SparkNLP](https://demo.johnsnowlabs.com/public/NER_EN/)

![Hands-on](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/hands-on.png)
Text samples (e.g. taken from the [New York Herald](https://gallica.bnf.fr/ark:/12148/bpt6k41282831.texteImage)) can be copy/paste to the demos. The following illustration shows an AllenNLP NER model applied to a paragraph of text.

![AllenNLP demo](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/allenNLP.jpg)

<sup>AllenNLP NER model applied to newspaper content</sup>

These out-of-the-box systems have the advantage of being immediately operational, especially for the English language. On the other hand, since NER is known to be domain sensitive, they will not provide the best results.

### Rule-based systems (linguistic grammar-based techniques)

Rule-based systems are the first approach used for NER. Manually-crafted rules are generally expressed as regular expressions which combine morphological clues (like uppercase), lexical clues (names, titles) and contextual (local grammar) clues.

Then the input text needs to traverse a finite-state automaton (their execution is fully “automatic” but they need manually-crafted rules). When the automaton strikes a matching rule, it leads to the action part of the rule for constructing the named entity annotation.

Some NER platforms like GATE, OpenNLP, SpaCy etc. support rule-based NER:
- [GATE](https://gate.ac.uk/) (graphical interface and Java API),
- [Apache OpenNLP](https://opennlp.apache.org/) (Java library)
- [SpaCy](https://spacy.io/usage/rule-based-matching) (Python library)
- [NOOJ](http://www.nooj-association.org) (Java app)
- [Unitex/GramLab](https://unitexgramlab.org/fr (IDE)

![Hands-on](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/hands-on.png) The impresso NER tutorial includes a hand-on session on a [rule-based](https://github.com/impresso/named-entity-tutorial-dh2019/blob/master/notebooks/1_Rule-based-NER.ipynb) system and its gazetteers component.
 
_Pro/Cons_:  
- Developers and linguists create language-specific and domain-specific linguistic resources (gazetteers, set of rules...), which can be very time consuming. These resources are used for development and evaluation. 
- Developer is in control of the overall annotation pipeline and 


### Machine learning (statistical models)

Annotators create annotated text corpora according to the target typology of entities.
Statistical model can then learns from these annotated data. 

Data is used for training, development and evaluation, and developer only specifies features,
statistical model, and learning algorithm.

_Pro/Cons_: 
- Tools are language-independent and the annotation task does not require skilled linguists. 
- But statistical NER typically requires a large amount of manually annotated training data (annotated data is in control).

The next sections introduce various machine learning-based NER. 
 
#### CRF (Conditional Random Fields)

Conditional random field (CRF) are a class of statistical modeling method used for structured prediction (introduction to Conditional Random Field are quoted in the resources section). A CRF model can take context into account and consider "neighboring" samples, an essential feature for text processing and particularly for NER, which can be cast as a sequence labeling problem. For natural language processing, linear chain CRFs are popular, which implement sequential dependencies in the predictions. Skip-chain CRF, another variant, can handle long-distance dependency between the text flow.

![Hands-on](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/hands-on.png) [Stanford NLP Group's named entity recognizer](https://nlp.stanford.edu/software/CRF-NER.html) is an implementation of linear chain CRF sequence models. Stanford NER is available for download and the package includes components for command-line invocation, running as a server and a Java API. It can also be tested [on line](http://nlp.stanford.edu:8080/ner/).

![Stanford NER](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/stanford.png)

Stanford NER has been used for applying NER to heritage newspapers during the [Europeana Newspapers project](https://www.ifla.org/files/assets/newspapers/Geneva_2014/s6-neudecker_faber_wilms-en.pdf). Annotated datasets (BIO tagging scheme) for a variety of languages can be downloaded from the project's [github](https://github.com/EuropeanaNewspapers/ner-corpora). A model for French, trained on 200 chunks of 1,000 words each extracted from newspapers (1870-1945) is available on [api.bnf.fr](https://api.bnf.fr/fr/texte-de-presse-annote-en-entites-nommees-du-projet-europeana-newspapers). A classical beginning-inside outside (BIO) tagging scheme is used to distinguish multiple adjacent instances
of the same type of named entity and a named entity spanning multiple words. After downloading the EN-Stanford.zip archive, open a terminal and launch the Java annotator:

```sh
> java -mx500m -cp stanford-ner.jar edu.stanford.nlp.ie.crf.CRFClassifier -loadClassifier BnF.ner-model.ser.gz -outputFormat inlineXML -textFile sample.txt 
```

It outputs an annotated text (inline IOB or inline XML formats) with 3 named entity categories (Person, Location, Organization).

```sh
Le naufrage du Titanic constitue bien la
plus effroyable catastrophe maritime que
l'on ait eu à enregistrer jusqu'à présent.
Après les angoisses suscitées par les 
premières dépêches annonçant l'accident, on
s'était remis à espérer. Les dépêches de
<I-LIEU>New-York</I-LIEU>, d'Halifax et 
de <I-LIEU>Montréa</I-LIEU>
avaient en partie dissipé Jes terribles 
appréhensions qui avaient d'abord étreint
tous les coeurs.
...
On y trouve cependant les noms de MM.
<I-PERS>Bruce Ismay</I-PERS>, président de la <I-ORG>White Star
Line</I-ORG>, J.-B. <I-PERS>Thayer</I-PERS>, président du 
<I-ORG>Pensylvania Raiiroad</I-ORG>.
```

![Hands-on](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/hands-on.png) This [post blog](https://www.depends-on-the-definition.com/named-entity-recognition-conditional-random-fields-python/) demonstrates how to use the CRF implementation provided by the sklearn Python package.

_Pro/Cons_: 
- CRF has higher accuracy than other classical methods (Hidden Markov model, MaxEnt).
– Training and inference can be slow.
- CRF, like all supervised training methods, requires data that has been annotated for a specific task. 
Enhancing supervised methods with unsupervised text representations can alleviate this
issue. These representations can be trained on large unannotated corpora and can learn implicit
semantic and syntactic information.


#### Distributional semantics 

Rule-based and statistical NLP methods consider words as atomic symbols. On the contrary, distributional semantics try to  quantifying and categorizing semantic similarities between linguistic items based on their distributional properties in very large corpora of language data. The underlying idea of distributional semantics can be summed up in this hypothesis: linguistic items with similar distributions have similar meanings. 

![Hands-on](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/hands-on.png) The [WebVectors demo](http://vectors.nlpl.eu/explore/embeddings/en/associates/) lets you submit a word and get its nearest semantic associates. Semantic similarity between words is calculated as a distance (cosine similarity) between their corresponding vectors. We can see that this similarity reflects both syntactic and semantic similarity.

![WebVectors](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/webvectors.png)

Capturing these distributional characteristics and using them for practical application (like word prediction, survey analysis, recommendation, etc.) to measure similarity between words, phrases, or documents can be done with a variety of techniques, from the vector space model (each word is represented by a vector, whose dimension corresponds to the size of the vocabulary) which results in very sparse vector space of high dimensionality, to word embedding techniques, which are a perfect input for numeric machine learning methods. 

Word embedding techniques rely on a variety of approaches, neural network inspired, probabilistic, algebraic.
word2vec (2013) is the most successful example of word embeddings. 

![Hands-on](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/hands-on.png) This [resource](https://jalammar.github.io/illustrated-word2vec/) visually explains the underlying concepts and the way word embeddings are trained from text data.

![Hands-on](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/hands-on.png) This [word2vec demo](https://remykarem.github.io/word2vec-demo/) trains word embeddings in the browser, given an input text. 

For a NER task, the hypothesis is made that word vectors belonging to the same NE category occur in close vicinity in the vector space of the word embeddings. Applying a classification approach on the vectors of words learns a decision boundary between the NER classes. The next figure illustrates this hypothesis with the [WebVectors demo](http://vectors.nlpl.eu/explore/embeddings/en/visual/). Proper nouns vectors are closely clustered.

![word vectors and NER](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/vectors.png)

_Pro/Cons_:
- Pre-trained word embeddings can be used in NLP tasks that use small amounts of labeled data.
- word2vec (and other similar approaches like GloVe or FastText) develops a unique representation for each word (by making a synthesis of its different possible contexts), which means polysemy and homonymy are not handled properly. Moderns approaches produce a representation of each word in its particular context in the sentence (such as ELMo, BERT, GPT).
- word2vec is vocabulary based. Most of the recent methods deal with frequent sequences of characters, which allows them to represent also "out of vocabulary" words (for which no representation has been previously learned) by combining representations of parts of these words.

####  Deep learning approaches 

Recurrent neural (RNN) network based models have been proposed to tackle sequence tagging problems like named entity recognition. 
Neural nets enable an effective representation learning and they have full access to contextual cues needed for NER.
A variety of NN based models for sequence tagging task have succeeded each other over the years, and they are considered as the [state of the art](https://link.springer.com/chapter/10.1007/978-3-030-58219-7_21): LSTM, bidirectional LSTM (BI-LSTM), LSTM networks with a CRF layer (LSTM-CRF), bidirectional LSTM networks with a CRF layer (BI-LSTM-CRF). Check out this [article](https://arxiv.org/pdf/1508.01991v1.pdf) for an introduction to these different architectures or [this one](https://www.diva-portal.org/smash/get/diva2:1394892/FULLTEXT01.pdf) for the theoretical background. On LSTM architecture, read this [post blog](http://colah.github.io/posts/2015-08-Understanding-LSTMs/). Chapter 9 of the [_SLP "bible"_](https://web.stanford.edu/~jurafsky/slp3/) is another essential reading.

In a NLP context, to understand a sentence we need to process the data in a given sequence, interpreting each word in the context of the words that have come before it.  RNN support processing of sequential data by the addition of a loop. This loop allows the network to step through sequential input data whilst persisting the state of nodes in the hidden layer between steps.

![RNN](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/rnn1.png)

RNN maintain a memory based on history information using a hidden layer or specially designed cells, which enables the model to predict the current output conditioned on long distance features.

![RNN memory](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/rnn2.png)

For a NER task, the network learns to output the most probable NER tags sequence. Its input layer represents features (one-hot-encoding for word feature or dense vector features). The input layer has the same dimensionality as feature size. Its output layer represents a probability distribution over named entity categories labels (it has the same dimensionality as size of NE categories).



![Hands-on](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/hands-on.png) [Sequence tagging with a LSTM using Python](https://www.depends-on-the-definition.com/guide-sequence-tagging-neural-networks-python/)

![Hands-on](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/hands-on.png) [impresso tutorial:  neural NER with Spacy and Flair](https://github.com/impresso/named-entity-tutorial-dh2019/tree/master/notebooks)

_Pro/Cons_:
- Character and word embeddings trained on large text corpora contain a lot of morphological and lexical information
- Explicit feature engineering can be reduced to a minimum
- Relatively small amounts of task-specific annotation data give good performance

#### Language models 

Big transformer-based language models like BERT ([Devlin et al., 2019](https://www.aclweb.org/anthology/N19-1423/)) have become increasingly popular in NLP due to their high performance. They are based on the principle of transfer learning: in the self-supervised pre-training phase they learn general language properties from large amounts of text, which can then be applied to specific downstream tasks through fine-tuning.  

Pre-training a big transformer model is rather resource intensive: it requires many GB of text data and gpu-accelerated machines. Fortunately, a lot of pre-trained models of different flavors can be freely downloaded from the [Huggingface repository](https://huggingface.co/models) and fine-tuned for your particular needs. Fine-tuning does not require as many computational resources as pre-training but it does require an annotated dataset for the task at hand.  

In order to fine-tune a language model for NER, an annotated NER dataset is required. Open source datasets are available for most major languages, but the quality does vary. Annotating a new dataset or supplementing an existing one might be necessary to have full control of the type of entities that are recognized.
As an example, in a library contest it might be of particular interest to have a model that can accurately recognize works of art and publishers. In order to do this, additional material migh have to be annotated and added to the model fine-tuning step."


![Hands-on](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/hands-on.png) AllenNLP platform makes available pretrained models like the Fine Grained Named Entity Recognition tagger: "This model identifies a broad range of 16 semantic types in the input text. It is a reimplementation of Lample (2016) and uses a bi-LSTM with a CRF layer, character embeddings and ELMo embeddings"). The Model Usage tab from the [AllenNLP NER demo page](https://demo.allennlp.org/named-entity-recognition/fine-grained-ner) shows how to proceed. See also this [tutorial](https://docs.allennlp.org/v1.0.0rc3/tutorials/getting_started/using_pretrained_models/).

A basic Python script ([AllenNLP](https://github.com/CENL-Network-Group-AI/Recipes/tree/master/NER/AllenNLP) folder) applied the model to a sample of the _New York Herald_:

```sh
>pip3  install allennlp==2.1.0 allennlp-models==2.1.0
>python3 AllenNLP-NER.py
```

![Hands-on](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/hands-on.png) This [resource](https://www.depends-on-the-definition.com/named-entity-recognition-with-bert/) shows how one can fine-tune the BERT model to perform named entity recognition. 

See also how a language model for [Swedish](https://github.com/Kungbib/swedish-bert-models) is first built and then used for classical NLP task like POS tagging and named entity recognition. 

![Hands-on](https://github.com/CENL-Network-Group-AI/Recipes/blob/master/images/hands-on.png)  A [Hugging Face NER demo for Swedish](https://huggingface.co/KB/bert-base-swedish-cased-ner) is available.

_Pro/Cons_:
- The best performances
- Training a transformer model is computationally intensive


## Other resources 
- [Named Entity Recognition and Classification on Historical Documents: A Survey](https://arxiv.org/abs/2109.11406),
Maud Ehrmann, Ahmed Hamdi, Elvys Linhares Pontes, Matteo Romanello, Antoine Doucet
- impresso project:
  - post blog: [Named entity processing in a nutshell](https://impresso-project.ch/news/2018/06/12/tradingzone-ner.html)
  - (extensive) NER tutorial: [Named Entity Processing for Digital Humanities tutorial, DH2019 conference](https://github.com/impresso/named-entity-tutorial-dh2019)
- Resources on NER:
  - A serie of blog posts on [practical NER](https://www.depends-on-the-definition.com/tags/named-entity-recognition/)
  - [Resources for named entities](https://damien.nouvels.net/resourcesen/) (datasets and more) and the [related paper](https://www.aclweb.org/anthology/L16-1534/)
  - [Datasets](https://github.com/juand-r/entity-recognition-datasets)
  - [CLEF HIPE 2020: Named Entity Recognition and Linking on Historical Newspapers](https://link.springer.com/chapter/10.1007/978-3-030-58219-7_21) (or the [CEUR extended version](https://infoscience.epfl.ch/record/281054)) evaluation campaign for English, German and French languages. Noisy OCR has a strong impact on performances.
  - [NLP-progress](http://nlpprogress.com/english/named_entity_recognition.html): a repository to track the progress in NER
  - [BIO tagging scheme](https://en.wikipedia.org/wiki/Inside%E2%80%93outside%E2%80%93beginning_(tagging)) for labelling text
- Conditional Random Fields:
  - Introduction to CRF: [EN](https://arxiv.org/abs/1011.4088); [FR](http://clement.chatelain.free.fr/docs/crf.pdf)
  - Stanford NER: Jenny Rose Finkel, Trond Grenager, and Christopher Manning. 2005. [Incorporating Non-local Information into Information Extraction Systems by Gibbs Sampling](http://nlp.stanford.edu/~manning/papers/gibbscrf3.pdf). Proceedings of the 43nd Annual Meeting of the Association for Computational Linguistics (ACL 2005), pp. 363-370. 
  - [CRF-NER with Python](https://www.depends-on-the-definition.com/named-entity-recognition-conditional-random-fields-python/)
- word2vec:
  - [Efficient Estimation of Word Representations in Vector Space](https://arxiv.org/abs/1301.3781) by Mikolov et. al
  - [Sequence Models in Machine Learning Course](https://www.coursera.org/learn/nlp-sequence-models), Andrew Ng, on Coursera
- Neural Networks:
  - [Explaining Recurrent Neural Networks](https://www.bouvet.no/bouvet-deler/explaining-recurrent-neural-networks)
  - [Speech and Language Processing](https://web.stanford.edu/~jurafsky/slp3/), Dan Jurafsky and James H. Martin, Chapter 9


## Implementations 
- NER for information retrieval on OCRed content:
  - [Retronews](https://www.retronews.fr/)
  - [impresso App](https://impresso-project.ch/theapp/about/)
  - [NewsEye demonstrator](https://platform.newseye.eu/)
- NER for automatic metadata generation:
  - [The European Holocaust Research Infrastructure project](https://blog.ehri-project.eu/2018/08/27/named-entity-recognition/) (EHRI)
- Anonymization/pseudonimisation:
  - [Pseudonymisation des décisions du Conseil d'État (FR)](https://guides.etalab.gouv.fr/pseudonymisation/en-pratique/)

