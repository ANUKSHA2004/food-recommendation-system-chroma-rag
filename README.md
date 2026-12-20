# Food Recommendation System Using ChromaDB and RAG

## Overview

This project focuses on building an intelligent Food Recommendation System using ChromaDB, Vector Similarity Search, Metadata Filtering, and Retrieval-Augmented Generation (RAG).

The system uses food-related information such as nutritional values, ingredients, cooking methods, and taste profiles to provide relevant food recommendations based on user queries.

## Project Objectives

- Build an interactive CLI-based food search interface.
- Implement vector similarity search using ChromaDB.
- Apply metadata filtering to refine food recommendations.
- Understand similarity scoring and semantic search.
- Develop a RAG-based chatbot for conversational food recommendations.

## Key Features

### 1. Interactive CLI Search
Allows users to search for food items through an interactive command-line interface.

### 2. Metadata Filtering
Filters food recommendations based on available attributes such as ingredients, nutritional information, and cooking methods.

### 3. Vector Similarity Search
Uses vector embeddings to identify food items with similar meanings or characteristics.

### 4. RAG-Based Food Recommendation Chatbot
Combines retrieval from ChromaDB with language model responses to provide context-aware food recommendations.

## Technologies Used

- Python
- ChromaDB
- Vector Embeddings
- Natural Language Processing (NLP)
- Retrieval-Augmented Generation (RAG)
- Large Language Models (LLMs)

## Project Workflow

1. Load the food dataset.
2. Process food descriptions and attributes.
3. Generate vector embeddings.
4. Store embeddings and metadata in ChromaDB.
5. Perform similarity searches.
6. Apply metadata filtering.
7. Retrieve relevant food information.
8. Generate conversational recommendations using RAG.

## Architecture

```text
          Food Dataset
                |
                v
         Data Processing
                |
                v
         Text Embeddings
                |
                v
            ChromaDB
                |
         +------+------+
         |      |      |
         v      v      v
        CLI  Filtering RAG
         |      |      |
         +------+------+
                |
                v
       Food Recommendations
```

## Learning Outcomes

Through this project, I explore:

- Vector database fundamentals.
- Embedding generation and storage.
- Semantic similarity search.
- Metadata filtering techniques.
- Retrieval-Augmented Generation.
- Conversational AI applications.
- Practical implementation of ChromaDB using Python.

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/food-recommendation-system-chroma-rag.git
```

Navigate to the project directory:

```bash
cd food-recommendation-system-chroma-rag
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Usage

Run the project using the relevant Python entry point after completing the lab setup.

## Project Background

This is a hands-on practice project based on the Coursera course:

**Vector Databases for RAG: An Introduction – IBM**

The project is intended for educational and learning purposes.

## Author

Created as part of my learning journey in Vector Databases, ChromaDB, and Retrieval-Augmented Generation (RAG).

