# what is MINI-RAG PROJECT
this is a minimal implementation of the RAG model for answering questions from existing data
## Requirements 

Python 3.11.9
For AI and machine learning systems, I recommend Python 3.11 (or 3.12 as a very close and practical alternative). I don't recommend Python 3.14 for environments that rely on heavy AI/ML libraries.

# Why is Python 3.11 the best choice for AI?

It offers ready and stable compatibility with ML and data science libraries: Many AI tools and libraries—such as PyCaret, which relies on dependencies like joblib/cloudpickle and scikit-learn—don't officially support Python 3.14, which can lead to installation errors or version conflicts when using 3.14.
Excellent integration with deployment tools and APIs: Packages such as FastAPI, Uvicorn and Pydantic run seamlessly on Python 3.11, making it easy to keep training and APIs in one cohesive environment.

1) Creating a virtual environment in Python 3.11: In the Terminal within VS Code, execute the following command inside your project folder to create an isolated environment (you can name it .venv or mini-rag-app-env): 
```bash
py -3.11 -m venv .venv

## Installation

### Install the required packages

```bash
$ pip install -r requirements.txt
```

### Setup the environment variables

```bash
$ cp .env.example .env
```

Set your environment variables in the `.env` file. Like `OPENAI_API_KEY` value
```