# Crick-chan - a question answering system 
* Participants: Kazuharu Arakawa and Kotone Itaya (Institute for Advanced Biosciences, Keio University)

## Introduction

Success of the [IBM Watson](https://en.wikipedia.org/wiki/Watson_(computer)) in the quiz show Jeopardy highlighted the potentials of state-of-the-art cognitive computing in answering natural language questions. IBM Watson, however, does not rely so much on semantics nor machine learning, but rather it is primarily based on queries on unstructured data, with statistical identification of answer domains (Lexical Answer Type). 

* [Ferrucci et al. (2010) AI Magazine](https://laplacian.files.wordpress.com/2011/02/aimagzine-deepqa.pdf)

IBM Watson software (DeepQA) is a system to answer a "word" matching the natural language quiz, searching through millions of pages of documents, including the entire text of Wikipedia. A scientific fact or knowledge is almost always written in natural language text in the form of manuscript, use of which is relatively less explored in the semantic web context. Therefore, here we aimed to develop a software system resembling DeepQA that finds a most relevant "sentence" (as opposed to a "word" in Watson) from millions of scientific documents. Since the software deals with the biological knowledge as a counterpart of "Watson", we named the software "Crick-chan". "-chan" is a postfix added when calling kids' names in Japanese, since our software is still quite immature compared to Watson.

## Architecture



