<div align="center">
    <img src="https://upload.wikimedia.org/wikipedia/it/thumb/e/e2/Stemma_unipi.svg/900px-Stemma_unipi.svg.png?20221226121859" width="300px" alt="Logo University of Pisa">
</div>
<h1 align="center" style="height: 60px;"></h1>
<h1 align="center" style="height: 60px;">UNIVERSITY OF PISA</h1>
<h2 align="center" style="height: 60px;">MASTER’S DEGREE IN ARTIFICIAL INTELLIGENCE AND DATA ENGINEERING</h2>
<h3 align="center">Multimedia Information Retrieval and Computer Vision</h3>
<div style="height: 40px;"></div>
<h2 align="center">RAGING BULL Group</h2>
<div style="height: 80px;"></div>

<div style="display: flex; justify-content: space-around;">
    <div style="width:200px;">
        <p>Professor:</p>
        <ul>
            <li>Nicola Tonellotto</li>
        </ul>
    </div>
    <div style="width:200px;">
        <p>Students:</p>
        <ul>
            <li>Cleto Pellegrino</li>
            <li>Giuseppe Soriano</li>
            <li>Massimiliano Romani</li>
            <li>Francesco Boldrini</li>
        </ul>
    </div>
</div>
<div style="height: 80px;"></div>
<hr>
<h3 align="center">A.Y. 2024/2025</h3>
<hr>

## Introduction

The idea behind this project is to develop a Language model capable of writing at least Shakespearean sentences, at best entire new plays inspired by Shakespeare and then compare the results in terms of loss of the functions. 

Following this idea, two types of models will be created, trained and tested: a Simple Feed Forward Neural Network and a Generative Pre-trained Transformer.

Both models are not capable of using raw text to train themselves: they need numbers. The best way to provide them numbers from a text is to use a `Tokenizer`, a function that takes as input a string containing text and provides as result a list of numbers.

The text is divided following the tokenizer's idea and each unique token receives a unique number that identifies it. This process is called `encoding` and given as input a text, provides a list of tokens' identifiers.

The list of tokens' identifiers can then be used to train the models.

Once the models are trained, they can generate a list of tokens' identifiers, which can be transformed back into text through the process of `decoding`. This process takes the list of tokens and create a text by substituting each number in the list with the token identified by the number.

As it is possible to see, the tokenizer plays a very important role in the performance of the model, since the number of parameters of the latter directly depends to the dimension of the `vocabulary`, which is the set of unique tokens of the tokenizer.

A single token can be any sequence of text, numbers or special characters, from a single character "a" to a single word "Romeo" to long and complex sentence like "to be or not to be that is the question". The more specific a token is, the more rare it will result and therefore difficult for the model to find its correct usage, but also the more the generated text will have the probability of having human sense. The simpler the token is, the less rare it will result and therefore the higher the probability that the neuron holding that token will be trained. At the same time, creating a grammatically, syntactically and sensible sentence by concatenating single characters and special characters like whitespace is more difficult than using entire sentences or even single words.

Therefore, finding the right dimensions of the vocabulary and the right algorithm to divide a text in tokens is the key to obtain the model with the best performance.

In this project it was decided to explore three solutions for a Tokenizer: a Char Tokenizer, a Syllable Tokenizer and a TikToken Tokenizer. These three choices will be better explained in the following sections, but the main idea was to use a simple, a medium complexity and a complex tokenizers to see which could be the results.