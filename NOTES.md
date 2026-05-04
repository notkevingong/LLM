# LLM from Scratch Notes

## A quick review:
### What is an LLM?
A large language model, a neural network that is designed to respond and interact with human text.

It is called a "large" language model because of the large amounts of training data and large number of parameters.

They utilize an architecture called the *transformer*, which allows them to pay attention to specific nuances and make predictions, making them more versatile and adept at handling the complexity of human language.

## Stages of building and using LLMs
Research shows LLMs built specifically for one purpose perform better at those tasks than general models like ChatGPT.

The general process of creating an LLM consists of pretraining and finetuning.

Pretraining is the initial, very broad phase where the model is trained on a large, diverse dataset to develop a broad understanding of language.

Finetuning uses this foundational model and narrows the dataset down (labeled dataset) for the specific task.

The two most popular categories of finetuning are instruction finetuning and classification task finetuning. Instruction finetuning means the labeled datasets provide and instruction and an answer for the LLM to check/compare with. Classification finetuning means the labeled datasets sort the texts into sections, like emails being sorted into spam/not spam.

There are later variants of the transformer architecture, one example being BERT (*bidrectional encoder representations from transformers*). While GPT (*generative pretrained transformers*) is built for generative tasks, BERT specializes in masked word prediction, where by using sentimental analysis and document categorization, BERT is able to detect the intent/feeling behind a piece of text. X uses BERT to detect toxic content.

## Closer look in the GPT Architecture

GPT models are competent text completion models, able to correct spelling, classify, or perform language translation. This is apparently impressive because they are pretrained on a relatively simple next word prediction task.

![Next-word prediction](image.png)

Next-word prediction task is a form of self supervised learning. This means that we do not have to use a pre-labeled dataset for training explicitly, but instead have the model use the next word in the sentence or document as the label the model is supposed to predict. ~~(wtf does this mean?)~~

Ah okay, basically, you can use a large unlabeled dataset and dedicate each last word in a series of words as a 'label'. After millions of iterations, there will be some pattern recognition/learning from the model, where in future generations, it will be able to use the context and current sentence structure to predict the next word. 

## Actually building an LLM

![The stages of building LLMs covered in this book include implementing the LLM
architecture and data preparation process, pretraining an LLM to create a foundation model,
and finetuning the foundation model to become a personal assistant or text classifier.](image-1.png)


