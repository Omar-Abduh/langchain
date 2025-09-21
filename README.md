# LangChain Hello World

## Requirements
- Python >= 3.12

## Installation
1. [Install uv](https://github.com/astral-sh/uv) (if not already installed):
	```bash
	pip install uv
	```
2. Initialize the project and install dependencies:
	```bash
	uv init
	uv add langchain langchain-openai python-dotenv isort black
	```

## Usage
Run the main script:
```bash
python main.py
```
You should see:
```
Hello from langchain!
```

## Development
Format code with Black and isort:
```bash
uv pip install black isort
black .
isort .
```
