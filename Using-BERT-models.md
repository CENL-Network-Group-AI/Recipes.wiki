# Using BERT models ![Statut](https://img.shields.io/badge/-on_going-yellow)

*Training or using a transformer-based model for a specific language* 

**Keywords**: BERT

**Approaches**: Transformers

**Tools**: Tensor Processing Unit (TPU), Huggingface Transformers, Pytorch


***

BERT (Bidirectional Encoder Representations from Transformers) is a Transformer-based machine learning technique for natural language processing (NLP), developed by Google (2018-). BERT is a bidirectional (it takes into account the context for each occurrence of a given word), unsupervised language representation, pre-trained on large plain text corpora. 



## Goals

BERT language models can be applied to natural language understanding tasks. Libraries end use case is finetuning these language models on specific tasks like summarizing large documents, classification, named entities recognition, etc.

## Educational resources

[Training a BERT model: the Norwegian use case](https://github.com/NBAiLab/notram) (presentation of the [Colossal Norwegian Corpus](https://docs.google.com/presentation/d/e/2PACX-1vSQDx9MdUYpxJoMPu_7aTd8o4U2V7FLb_FpfkLCOAbh5iKeC9r8gV35Gz61q8cTLXeMSJx_n01aBQhA/pub?start=false&loop=false&slide=id.p1))



### National Library of Sweden

The National Library of Sweden/KBLab releases three pretrained language models based on BERT and ALBERT. The models are trained on aproximately 15-20GB of text (200M sentences, 3000M tokens) from various sources (books, news, government publications, swedish wikipedia and internet forums) aiming to provide a representative BERT model for Swedish text. A more complete description is available in this paper: ["Playing with words at the National Library of Sweden - Making a Swedish BERT"](https://arxiv.org/abs/2007.01658).



## Other resources 

## Implementations 

This [Recipe]() shows how the Swedish BERT model have been used for a NER use case.



