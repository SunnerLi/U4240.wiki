# Word Embedded (GloVe)

##  Abstract    
This is the revision edition about the gloVe model, which is clone from [here](https://github.com/GradySimon/tensorflow-glove). The origin repository didn't have save function. Moreover, my computer cannot train the whole corpus instantly. As the result, this program provide the additional functions.    

## Usage
After the statistic, you can reboot the computer. This indirect change can release the memory, and reduce the loading of the computer.     
Statistic:

```python
model = tg.GloVeModel(embedding_size=80, context_size=100, max_vocab_size=100000)
model.fit_to_corpus([open('text10', 'r').read().split()], split=True)
model.buils_matrix()
```

For a more complete introduction, see the [Getting Started notebook](https://github.com/GradySimon/tf-glove/blob/master/Getting%20Started.ipynb).

## Credits
Naturally, most of the credit goes to Jeffery Pennington, Richard Socher, and Christopher Manning, who developed the model, published a paper about it, and released an implementation in C.

Thanks also to Jon Gauthier ([@hans](https://github.com/hans)), who wrote a Python implementation of the model and a blog post describing that implementation, which were both very useful references as well.

## References
- Pennington, J., Socher, R., & Manning, C. D. (2014). [Glove: Global vectors for word representation](http://nlp.stanford.edu/pubs/glove.pdf). Proceedings of the Empiricial Methods in Natural Language Processing (EMNLP 2014), 12, 1532-1543.
- [stanfordnlp/GloVe](https://github.com/stanfordnlp/GloVe) - Pennington, Socher, and Manning's C implementation of the model
- [hans/glove.py](https://github.com/hans/glove.py) - Jon Gauthier's Python implementation
- [A GloVe implementation in Python](http://www.foldl.me/2014/glove-python/) - Jon's blog post on the topic
