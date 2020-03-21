# Choice

The following algorithms are only sketched out here.
They are not meant to be combined except maybe in a separate but parallel way.

## Overview

In this table let _p_ denotes the number of pictures in the library.

| Method | Execution speed at runtime | Preparation? |
|--------|----------------------------|------------------------|-------------------|
| Text Embedding + Cosine similarity | _p_ × Cosine Similarity calculation + 1 × model execution | Yes | 
| Scoring Model | _p_ × model execution | No |
| Tags + Weighted Tag Similarity | _p_ × Weighted Tag Similarity calculation + 1 × model execution | Yes |

***

## Text Embedding + Cosine similarity

### In advance

* Train a model (A) to generate a text embedding for a given text
* Train a model (B) to mimic the embedding of associated texts for a given picture
  * Maximize the Cosine Similarity between text embedding and mimiced embedding

### Preparation

* Execute B on every picture of the library and store the results in a database

### At runtime

* Execute A on the associated text
* Suggest pictures with highest Cosine Similarity between result of A and stored result of B

***

## Scoring Model

### In advance

* Train a model (A) to guess whether a given picture belongs to a given text

### At runtime

* Execute A using the associated text in combination with each picture in the library
* Suggest pictures with highest result of A

***

## Tags + Weighted Tag Similarity

### In advance

* Train a model (A) to extract the most important tags from a given text
   * *Problem: Missing samples*
* Train a model (B) to mimic the tags of the associated text for a given picture
   * Simple multi-class image classification

### Preparation

* Execute B on every picture of the library and store the tags in a database

### At runtime

* Execute A on the associated text
* Suggest pictures with highest Weighted Tag Similarity between result of A and stored result of B