# QueryMind: SQL-Agent Q&A and RAG Chatbot for Multiple Databases

QueryMind is an agentic chatbot that answers questions over several data sources: two SQLite databases (travel and Chinook), two vector databases (short stories and an airline policy FAQ), and web search. An LLM agent graph decides which tool to use for each question. The app runs in a Gradio UI, and LangSmith is used to monitor the agents.

Live demo: https://huggingface.co/spaces/7beshoyarnest/QueryMind

## Credit

This project is adapted from the open-source "AgentGraph" project in Farzad-R's Advanced-QA-and-RAG-Series: https://github.com/Farzad-R/Advanced-QA-and-RAG-Series. The overall architecture and much of the code structure come from that series. Changes in this repo: the LLM runs on Groq (`openai/gpt-oss-120b`) instead of OpenAI, plus a Dockerfile and a Hugging Face Spaces deployment.

## Tools the agent can use

- Travel SQL agent: questions over the travel SQLite database
  
- Chinook SQL agent: questions over the Chinook (music store) SQLite database
  
- Stories RAG: retrieval over a vector database of short stories
  
- Airline policy RAG: retrieval over a vector database of an airline policy FAQ
  
- Tavily search: web search

## Key frameworks

Groq (`openai/gpt-oss-120b`), LangChain, LangGraph, LangSmith, ChromaDB, Tavily Search and Gradio.

## Installation and execution

1. Clone the repository:
   ```bash
   git clone https://github.com/7BeshoyArnest/QueryMind.git
   cd QueryMind
   ```
   
2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # Linux / macOS
   source venv/bin/activate
   ```
   
3. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. The travel and Chinook SQLite databases and the prebuilt vector databases are already in the `data` folder. Their sources are listed under "Data sources" below.
   
5. Create a `.env` file and add `GROQ_API_KEY`, `TAVILY_API_KEY` and `LANGCHAIN_API_KEY`.
   
6. Only if you change the documents or the vector databases are missing, rebuild them:
   ```bash
   python src/prepare_vector_db.py
   ```
7. Run the app:
   ```bash
   python src/app.py
   ```

Open the Gradio URL printed in the terminal and start chatting. Sample questions are in `sample_questions.txt`.

## Docker

```bash
docker build -t querymind .
docker run -p 7860:7860 \
  -e GROQ_API_KEY=your_key \
  -e TAVILY_API_KEY=your_key \
  -e LANGCHAIN_API_KEY=your_key \
  querymind
```

Note: the `CMD` line in the Dockerfile must use a forward slash, `CMD ["python", "src/app.py"]`. A backslash path does not work in a Linux container.

## Using your own database

1. Put your data in the `data` folder.
 
2. Update the settings in `configs/tools_config.yml`.

3. Load them in `src/agent_graph/load_tools_config.py`.

For unstructured documents, point the config at your document folder and run `python src/prepare_vector_db.py`. App settings live in the YAML files in `configs` and are loaded by `src/chatbot/load_config.py` and `src/agent_graph/load_tools_config.py`.

## Project schemas

![High-level overview](images/high-level.png)

![Detailed schema](images/detailed_schema.png)

![Graph schema](images/graph_image.png)

![SQL-agent strategy for large databases](images/large_db_strategy.png)

## Chatbot UI

![Chatbot UI](images/UI.png)

## LangSmith monitoring

![LangSmith](images/langsmith_Screenshot.png)

## Data sources

- Travel SQL database: https://www.kaggle.com/code/mpwolke/airlines-sqlite
  
- Chinook SQL database: https://database.guide/2-sample-databases-sqlite/

- Stories vector database (documents in `data/unstructured_docs/stories`)
  
- Airline policy FAQ vector database (documents in `data/unstructured_docs/swiss_airline_policy`)
