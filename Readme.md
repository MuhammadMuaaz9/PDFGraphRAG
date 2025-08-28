# GraphRAG

A project that extracts knowledge graphs and vector embeddings from PDF documents using LangChain, Neo4j, and OpenAI. It enables advanced querying and retrieval-augmented generation (RAG) over document content.

## Features

- Load PDF documents and extract text
- Convert document content into graph structures using LLMs
- Store graph data in Neo4j for semantic querying
- Generate and store vector embeddings for similarity search
- Query the graph database using natural language

## Requirements

- Python 3.8+
- Neo4j database (cloud or local)
- OpenAI API key
- LangChain, Neo4j, dotenv, PyMuPDF, and related libraries

## Setup

1. Clone this repository.
2. Install dependencies:
    ```sh
    pip install -r requirements.txt
    ```
3. Set up your `.env` file with the following variables:
    ```
    NEO4J_URI=bolt://localhost:7687
    NEO4J_USERNAME=neo4j
    NEO4J_PASSWORD=your_password
    OPENAI_API_KEY=your_openai_key
    ```
4. Place your PDF file in the project directory (default: `mypdf.pdf`).
5. Run the notebook `GraphRag.ipynb` in VS Code or Jupyter.

## Usage

- The notebook demonstrates loading a PDF, extracting graph data, storing it in Neo4j, and querying using natural language.
- Modify the notebook to use your own documents or queries.

👨‍💻 Author Muhammad Muaaz