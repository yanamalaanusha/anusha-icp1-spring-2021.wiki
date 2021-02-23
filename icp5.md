# TF-IDF = Term Frequency (TF) * Inverse Document Frequency (IDF)
TF-IDF is a statistical measure that evaluates how relevant a word is to a document in a collection of documents. This is done by multiplying two metrics:  how many times a word appears in a document, and the inverse document frequency of the word across a set of documents.
The term frequency of a word in a document. There are several ways of calculating this frequency, with the simplest being a raw count of instances a word appears in a document. Then, there are ways to adjust the frequency, by length of a document, or by the raw frequency of the most frequent word in a document.The inverse document frequency of the word across a set of documents. This means, how common or rare a word is in the entire document set. The closer it is to 0, the more common a word is. This metric can be calculated by taking the total number of documents, dividing it by the number of documents that contain a word, and calculating the logarithm.

TF (Term Frequency) – In the context of term and document, TF is defined as the number of times a term appears in a document. Term and Document are independent variables and TF is dependent on these. Let us denote TF as a function of term (t) and document (d) : TF(t,d).

DF (Document Frequency) – In the context of term and all the documents in corpus, DF is defined as the number of documents that contain the term. Term and Document Corpus are independent variables and DF is dependent on these. Let us denote DF as a function of term (t) and document corpus (D) : DF(t,D).


Create 5 separate text files containing text data (blogs,news articles etc)and perform the following Tasks:
a).Find out the top10 TF-IDF words for the above input.
<img src="https://user-images.githubusercontent.com/77987081/108803779-870f5900-75c1-11eb-806b-9cc677dd7ebb.png" alt="alt text" width="700" height="350">

b.)Find out the top10 TF-IDF words for the lemmatized input
<img src="https://user-images.githubusercontent.com/77987081/108803919-f08f6780-75c1-11eb-88cd-8ce1e8d1b175.png" alt="alt text" width="700" height="350">
c).Find out the top10TF-IDF words for the n-gram based input.
<img src="https://user-images.githubusercontent.com/77987081/108804074-48c66980-75c2-11eb-9de5-3b31e7b53d32.png" alt="alt text" width="700" height="350">


2.Write a simple spark program to read a dataset and find the W2V similar words (words with higher cosine similarity) for the Top10 TF-IDF Words
a.Try without NLP
<img src="https://user-images.githubusercontent.com/77987081/108804195-97740380-75c2-11eb-8ecd-975f282afe17.png" alt="alt text" width="700" height="350">

b.Try with Lemmatization
<img src="https://user-images.githubusercontent.com/77987081/108804249-c38f8480-75c2-11eb-80b6-7dea12a9aeb2.png" alt="alt text" width="700" height="350">

c.Try with NGrams
<img src="https://user-images.githubusercontent.com/77987081/108804307-ed48ab80-75c2-11eb-9c91-e3ca5aafee01.png" alt="alt text" width="700" height="350">

1)Summarize what you learned in this Lesson
Information Retrieval,Vector Space Model,Term Frequency,Document Frequency,word2vec,Global vectors for word Represention.

2)Did you successfully complete your ICP?
yes

3)Github link
<img src="https://user-images.githubusercontent.com/77987081/108806474-c6d93f00-75c7-11eb-86dd-0fd4dad86db5.png" alt="alt text" width="700" height="350">
https://github.com/yanamalaanusha/anusha-icp1-spring-2021/tree/main/ICP%205

4)Documentation / wiki Report Link
https://github.com/yanamalaanusha/anusha-icp1-spring-2021/tree/main/ICP%205/Documentation
https://github.com/yanamalaanusha/anusha-icp1-spring-2021/wiki/icp5

5)Video Link of your ICP execution (YouTube or another video platform)
https://youtu.be/cJxx4wZy03g

6)Difficulty Level of the Lesson (Tutorial/ICP/Assignment) 
easy