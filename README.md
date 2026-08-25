# Sherlock Holmes RAG

A mini Retrieval-Augmented Generation (RAG) project based on *The Adventures of Sherlock Holmes*.

## Project Overview

While reading *The Adventures of Sherlock Holmes*, I found myself going back through the book whenever I forgot a character, event, or important detail.

So I built a simple RAG system that allows me to ask questions about the book and retrieve relevant information from its content.

The system combines semantic retrieval with Google Gemini to generate answers based on the retrieved passages.

## How It Works

PDF Book
↓
Text Extraction
↓
Text Chunking
↓
Embeddings
↓
FAISS Vector Database
↓
Semantic Retrieval
↓
Relevant Context
↓
Google Gemini
↓
Final Answer

## Tech Stack

- Python
- Google Colab
- LangChain
- Sentence Transformers
- FAISS
- Google Gemini API
- Retrieval-Augmented Generation (RAG)

## Key Features

- Converts book content into searchable chunks
- Generates embeddings for the chunks
- Stores embeddings in a FAISS vector database
- Retrieves relevant passages based on the user's question
- Uses Gemini to generate a context-based answer

## Example

### Question

How does Sherlock Holmes solve cases?

### Process

The system retrieves the most relevant passages from the book and provides them as context to Gemini.

### Output

Gemini generates an answer based on the retrieved context.

## Project Status

Working prototype / mini RAG project.

## Future Improvements

- Add a web interface
- Add source citations for retrieved passages
- Improve retrieval with reranking
- Add conversation history
- Deploy the application
