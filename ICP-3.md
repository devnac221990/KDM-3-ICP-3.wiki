# 1.Using python libraries or custom code perform the following tasks:

•IE: Triplet Extraction
Perform triplet extraction on input sentences of your choice.            

Description:  
1) The task 1 was to perform a manual Triplet extraction using the python library/ custom code.
2) The library used for the task is spacy and wordnet.
3) The triplet extraction is one of the basic implementations used for Information extraction from a given input text. In the given input sentence. there 
   is a set of three items  (a subject, predicate and an object).
   Example: Delhi is the capital of India
            Delhi is located in India

# Objective 1: Perform triplet extraction on input sentences of your choice.

# Design/Implementation:
1) Install the spacy libraries
2) After installation downloading spacy's model for English language and loading the model
![Alt text](https://github.com/devnac221990/KDM-3-ICP-3/blob/main/Screenshots/Task%201.JPG?raw=true "Downloading Libraries")

![Alt text](https://github.com/devnac221990/KDM-3-ICP-3/blob/main/Screenshots/task%201.2.JPG?raw=true "Importing Libraries")

3) Importing the required dependencies and splitting the sentences by using the spacy model
4) Splitting the word into tokens. To process the sentences we use a _Dep tag to every word to know whether a word is a subject or object etc.
![Alt text](https://github.com/devnac221990/KDM-3-ICP-3/blob/main/Screenshots/task%201.3.JPG?raw=true "Tokenizing")
5) After tokenizing the sentence we perform lemmatization and the required pre-processing steps. After that, we will extract the triplets from the given sentences
![Alt text](https://github.com/devnac221990/KDM-3-ICP-3/blob/main/Screenshots/task%201.5.JPG?raw=true "Triplet extraction")
![Alt text](https://github.com/devnac221990/KDM-3-ICP-3/blob/main/Screenshots/task%201.6.JPG?raw=true "Result")

# Objective 2: WordNet Task: (use the nltk wordnet library provided in the source code) 
# Perform following lexical relations:
1.Hyponym (a more specific concept)
2.Hypernym (a more general concept)
3.Meronym (denotes a part of something)
4.Holonym (denotes membership to something)
5.Entailment (denotes how verbs are involved)

# Description:
1) The task is to extract lexical relations from words using the wordnet library.
2) Since wordnet focuses on the relationship between words and their definitions, it can help in understanding the linguistic relations like hyponym, hypernym, meronym, holonym and entailments.
3) Hyponym and hypernym are used for the extraction of specific and general concepts respectively that can be applied on words.
4) Meronyms and holonyms determine the part-whole relationship. Meronym depicts the part and holonym refers to the entire thing.
5) Entailments - when a particular word is used to imply a word with a similar meaning or context it is called entailment example - listening means hearing

# Design/Implementation:
1) The implementation is performed using wordnet library.

![Alt text](https://github.com/devnac221990/KDM-3-ICP-3/blob/main/Screenshots/Task%202.1.JPG?raw=true)

a) Hyponym 

A hyponym is used to perform the extraction of a specific concept from a given text or word. 
When we talk about the word country the hyponyms are various like state, developing_country, foreign_country

![Alt text](https://github.com/devnac221990/KDM-3-ICP-3/blob/main/Screenshots/Task%202.2.JPG?raw=true)

b) Hypernym
A hypernym as compared to a hyponym refers to the extraction of the general concept with respect to a given word.
For the same example country, the hypernym would be a political_unit

c) Meronyms 

Meronyms refer to the part of a specific thing. Example the body has various parts so in the example we can see the result depicts various parts of the human body

![Alt text](https://github.com/devnac221990/KDM-3-ICP-3/blob/main/Screenshots/Task%202.3.JPG?raw=true)

![Alt text](https://github.com/devnac221990/KDM-3-ICP-3/blob/main/Screenshots/Meronym%20example.JPG?raw=true)

d) Holonyms

The Holonyms refers to the whole object, not a part of it, for example, the hand is a part of the arm.

![Alt text](https://github.com/devnac221990/KDM-3-ICP-3/blob/main/Screenshots/Hand%20example%20holonym.JPG?raw=true)

e) Entailments

Entailment refers to a word which has the same implied meaning with respect to the input word.

![Alt text](https://github.com/devnac221990/KDM-3-ICP-3/blob/main/Screenshots/Task%202.3.JPG?raw=true)

## Video Link: https://github.com/devnac221990/KDM-3-ICP-3/blob/main/Video/ICP%203.mkv

