# What is a LLM ???

A large language model is a sophisticated mathematical function that predicts what word comes next for any piece of text.
![[Pasted image 20261212124030.png]]

But that does not mean it spits out a single next possible word rather a list of words with various probabilities.

![[Pasted image 20261212124152.png]]

So LLMs work because of their parameters/weights which are in hundred of billions in magnitude.

They are trained via providing text and asked to provide next probability word and then compared against actual truth. An algorithm called backpropagation is used to tweak all of the parameters in such a way that it makes the model a little more likely to choose the true last word and a little less likely to choose all the others. 

When you do this for many, many trillions of examples, not only does the model start to give more accurate predictions on the training data,but it also starts to make more reasonable predictions on text that it's never seen before.

Above is a very long and expensive process called pre-training and re-enforcement learning.

Prior to 2017, most language models would process text one word at a time, but then a team of researchers at Google introduced a new model known as the transformer.

# Transformer

The very first step inside a transformer, and most other language models for that matter, is to associate each word with a long list of numbers.(embeddings)

![[Pasted image 20261212130504.png]]

What makes **transformers unique is their reliance on a special operation known as attention**. This operation gives **all of these lists of numbers a chance to talk to one another** and **refine the meanings they encode based on the context around, all done in parallel**.