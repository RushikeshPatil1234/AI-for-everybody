RAG Question Answering on "AI For Everybody"
About this project

So in this project I made a system which can answer the questions from the book AI For Everybody by Mohammad AL-Biltaji, its a 90 page pdf. I used RAG for this (Retrieval-Augmented Generation). Basically first it find the related part from the book and then the LLM write answer from that. I build it in Google Colab.

How it work

First we prepare the book:

Read the pdf and take out the text from all pages
Cut the text into small chunks
Make embeddings of every chunk, means convert it into numbers so machine can compare the meaning
Store all this in vector database

Then when we ask question:

Question is also converted into embedding with same model
Database give back 5 chunks which are most close to the question
These chunks and question goes into the prompt
Gemini read it and give the answer

One thing I was confuse about, Gemini dont access the database at all. It only see what we put inside the prompt.

Tools I used
pypdf for reading the pdf
Sentence Transformers for embeddings (384 dimension)
ChromaDB as vector database
Google Gemini (3.5 Flash-Lite) for answers
Google Colab
Chunking

I used fixed size chunking. Each chunk is having 100 words and 30 words are repeat in next chunk, so the meaning dont get lost when text is cutting.

About the prompt

I told the model to answer only from the given context and keep it short. If answer is not there then it should say it dont know. This help to stop the made up answers, but not 100% .

Testing

Some questions I used for testing:

What is binary, and why do computers use it?
How does the chain rule help in backpropagation?
How is Attention different from RNNs and LSTMs?
What is the difference between a reward and a return?
How much does the 5 kW plan cost? (this is not in book, so it should say I don't know)
Problem I faced

The answers was coming incomplete and sometimes it just say "I don't know". After checking I found that my chunks has no spaces between the words, all words was stick together. So search was bringing wrong text.

I fixed it by joining the words with space and stored the chunks again. After that the chain rule question gave correct answer.

What I learn from this: if answer is wrong, first check what text is retrieved. If info is not there then problem is in search or chunking, not in prompt.

Limitations
Text inside the images is not extracted
Page headers and page numbers are also mixed in the text
Fixed size chunk can cut explanation from middle
Answer dont show from which page or chapter it come
Database is gone when Colab session end, if we dont save it
Next steps
Try structure based chunking (chapter, subheading, paragraph)
Add page and chapter details in each chunk
Compare both chunking method on same questions