# RAG-Chatbot

A Retrieval-Augmented Generation (RAG) chatbot built with LangChain that can answer questions based on documents (PDFs, web pages, etc.) using both local and cloud-based language models.

## Features

- **Multiple LLM Support**: Works with both OpenAI models (GPT-3.5, GPT-4) and local models via Ollama (Llama2, Mixtral, etc.)
- **Document Processing**: Load and process PDF files and web content
- **Vector Storage**: In-memory vector store using DocArray for fast retrieval
- **Semantic Search**: Find relevant context using embeddings
- **Flexible Pipeline**: Easy-to-customize LangChain chains
- **Streaming Support**: Real-time response generation
- **Batch Processing**: Process multiple queries efficiently

## Prerequisites

- Python 3.8 or higher
- For local models: [Ollama](https://ollama.ai) installed and running
- For OpenAI models: OpenAI API key

## Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/RAG-Chatbot.git
cd RAG-Chatbot
```

2. Create a virtual environment (recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Set up environment variables:
```bash
cp .env.example .env
```

Edit `.env` and configure your settings:
```env
OPENAI_API_KEY=your_openai_api_key_here  # If using OpenAI models
MODEL=llama2  # Options: llama2, mixtral:8x7b, gpt-3.5-turbo, gpt-4
PDF_PATH=data/Story.pdf  # Path to your PDF file
```

5. (Optional) If using local models, install and run Ollama:
```bash
# Install Ollama from https://ollama.ai
# Then pull the model you want to use:
ollama pull llama2
# or
ollama pull mixtral:8x7b

# Start Ollama server:
ollama serve
```

## Usage

### Running the Jupyter Notebook

1. Start Jupyter:
```bash
jupyter notebook
```

2. Open `local.ipynb` and run the cells sequentially

### Using the RAG Pipeline

The notebook demonstrates several key features:

1. **Basic Model Testing**: Test your chosen LLM with simple prompts
2. **PDF Processing**: Load and split PDF documents
3. **Vector Store Creation**: Create embeddings and store documents
4. **RAG Chain**: Build a retrieval-augmented generation pipeline
5. **Query Processing**: Ask questions about your documents

Example query:
```python
chain.invoke({"question": "What is the main topic of the document?"})
```

## Project Structure

```
RAG-Chatbot/
├── .env.example          # Environment variable template
├── .gitignore           # Git ignore rules
├── README.md            # This file
├── requirements.txt     # Python dependencies
├── local.ipynb         # Main Jupyter notebook
└── data/               # Directory for your documents (create this)
    └── Story.pdf       # Your PDF files go here
```

## Configuration

### Model Selection

In your `.env` file, set the `MODEL` variable:

- **Local models** (requires Ollama):
  - `llama2` - Llama 2 model
  - `mixtral:8x7b` - Mixtral 8x7B model
  - Other Ollama models

- **OpenAI models** (requires API key):
  - `gpt-3.5-turbo` - GPT-3.5 Turbo
  - `gpt-4` - GPT-4

### Document Processing

Place your PDF files in the `data/` directory and update the `PDF_PATH` in your `.env` file.

## Key Components

### Document Loaders
- **PyPDFLoader**: Load and split PDF documents
- **WebBaseLoader**: Load content from web pages

### Embeddings
- **OpenAIEmbeddings**: For OpenAI models
- **OllamaEmbeddings**: For local Ollama models

### Vector Stores
- **DocArrayInMemorySearch**: In-memory vector storage for fast retrieval

### Chains
- **Simple Chain**: Prompt → Model → Parser
- **RAG Chain**: Question → Retriever → Prompt → Model → Parser

## Troubleshooting

### Common Issues

1. **"OPENAI_API_KEY not found"**
   - Make sure you've created a `.env` file from `.env.example`
   - Add your OpenAI API key to the `.env` file

2. **"Connection refused" with Ollama**
   - Ensure Ollama is running: `ollama serve`
   - Check that the model is installed: `ollama list`

3. **"No module named 'langchain'"**
   - Install dependencies: `pip install -r requirements.txt`

4. **PDF not found**
   - Create a `data/` directory in the project root
   - Place your PDF files there
   - Update `PDF_PATH` in `.env`

## Advanced Usage

### Custom Prompt Templates

Modify the prompt template in the notebook:
```python
template = """
Your custom prompt here.

Context: {context}
Question: {question}
"""
```

### Adjusting Chunk Size

For better retrieval, adjust chunk parameters:
```python
RecursiveCharacterTextSplitter(
    chunk_size=1000,      # Larger = more context, fewer chunks
    chunk_overlap=200     # Higher = more overlap between chunks
)
```

### Batch Processing

Process multiple questions efficiently:
```python
questions = ["Question 1?", "Question 2?", "Question 3?"]
results = chain.batch([{"question": q} for q in questions])
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is open source and available under the MIT License.

## Acknowledgments

- Built with [LangChain](https://github.com/langchain-ai/langchain)
- Supports [Ollama](https://ollama.ai) for local models
- Uses [OpenAI](https://openai.com) for cloud-based models

## Support

If you encounter any issues or have questions, please open an issue on GitHub.