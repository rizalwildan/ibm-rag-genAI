# IBM RAG: Retrieval-Augmented Generation with LangChain

## Overview

This project demonstrates Retrieval-Augmented Generation (RAG) using IBM technologies and LangChain. It combines large language models (LLMs) with document retrieval to provide more accurate and context-aware responses.

## Features

- Integrates LLMs with LangChain for advanced conversational AI.
- Supports document retrieval for context-aware answers.
- Easily customizable for different data sources and LLMs.

## Requirements

- Python 3.8+
- [LangChain](https://github.com/langchain-ai/langchain)
- IBM Watson or other supported LLMs
- Additional dependencies listed in `pyproject.toml` and `uv.lock`

## Installation

```zsh
# Clone the repository
git clone https://github.com/your-org/ibm-rag.git
cd ibm-rag

# Install dependencies
pip install -r requirements.txt
# Or, if using poetry:
poetry install
```

## Usage

### Jupyter Notebook

Explore and experiment with RAG in `llm-with-langchain.ipynb`:

```zsh
jupyter notebook llm-with-langchain.ipynb
```

## Configuration

- Edit `pyproject.toml` to customize dependencies.
