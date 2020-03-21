# Choice

The following algorithms are only sketched out here.
They are not meant to be combined except maybe in a separate but parallel way.

## Text Embedding + Cosine similarity

### In advance

* Train a network to generate a text embedding for a given text
* Train another network to mimic the average embedding of related texts for a given image
  * Maximize the cosine similarity between averaged text embedding and mimiced embedding

### Preparation

* Generate the mimiced averaged text embeddings for all images on the server and store them in some database

### At runtime

* Generate the text embedding for the whole current textual context
* Sort images descending based on cosine similarity to their mimiced embeddings
* Suggest images in that order

## Scoring Model

### In advance

* Train a neural network to guess whether a image belongs to a text

### At runtime

* Use the prepared neural network to predict the probability that the image belongs to the current context for all images on the server
* Sort all images based on that probability and suggest them in descending order