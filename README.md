# ◇ QueryMind: Natural Language to SQL Generator

Ask questions about your data in plain English and get a ready-to-run SQL query based on your own database schema.

QueryMind *only generates SQL*. It never connects to or runs anything against your database. You copy the generated query into your own SQL client (MySQL Workbench, DBeaver, psql, etc.) and run it there.

## Features

- Converts plain-English questions into SQL using your pasted schema
- Accepts any schema format: column lists, CREATE TABLE statements, or simple table outlines
- Clean Streamlit interface with a scrolling conversation history
- One-click example questions to get started
- Built-in copy button on every generated query
- API key kept in a .env file, never entered in the UI and never committed to git

## How It Works

1. Paste your table schema into the sidebar.
2. Type a question, e.g. "Show me the top 5 products by quantity sold."
3. QueryMind sends your schema and question to *Llama 3.1 70B Instruct* via the NVIDIA API.
4. The model returns a single SQL statement, which QueryMind cleans (removing any markdown code fences) and displays.
5. Copy the query and run it in your own SQL client.

## Tech Stack

- *Python 3.9+*
- **[Streamlit](https://streamlit.io/)** for the UI
- **[OpenAI Python SDK](https://github.com/openai/openai-python)** as the client for NVIDIA's OpenAI-compatible endpoint
- **[NVIDIA API Catalog](https://build.nvidia.com/)** hosting meta/llama-3.1-70b-instruct
- *python-dotenv* for loading environment variables

## Getting Started

### Prerequisites

- Python 3.9 or newer
- A free NVIDIA API key from [build.nvidia.com](https://build.nvidia.com/)

### Installation

bash
git clone https://github.com/Shrayashree-Mitra/QueryMind-Natural-Language-to-SQL-generator.git
cd QueryMind-Natural-Language-to-SQL-generator

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt


### Configuration

Copy the example environment file and add your key:

bash
cp .env.example .env


Then edit .env:


NVIDIA_API_KEY=your_nvidia_api_key_here


| Variable | Description |
| --- | --- |
| NVIDIA_API_KEY | Your NVIDIA API key. Required. |

The base URL (https://integrate.api.nvidia.com/v1) and model (meta/llama-3.1-70b-instruct) are set as constants at the top of sqlApp.py. Change them there if you want a different model.

.env is listed in .gitignore, so your key won't be committed.

### Run the App

bash
streamlit run sqlApp.py


Open the URL Streamlit prints (usually http://localhost:8501).

## Usage

1. *Paste your schema* in the sidebar. For example:

   
   customers
     customer_id INT
     name VARCHAR(100)
     email VARCHAR(100)

   orders
     order_id INT
     customer_id INT
     order_date DATE
     total_amount DECIMAL(10,2)
   

2. *Wait for the "Ready" indicator* in the sidebar (it turns on once the API key is found and a schema is pasted).
3. *Ask a question* and click *Ask →*.
4. *Copy the generated SQL* and run it in your own SQL client.

### Example questions

| Question | Example output |
| --- | --- |
| Customers who have never placed an order | SELECT c.* FROM customers c LEFT JOIN orders o ON c.customer_id = o.customer_id WHERE o.order_id IS NULL; |
| Total orders placed this month | SELECT COUNT(*) FROM orders WHERE MONTH(order_date) = MONTH(CURRENT_DATE()) AND YEAR(order_date) = YEAR(CURRENT_DATE()); |

Actual output depends on the model and your schema.

## Project Structure


.
├── sqlApp.py          # Streamlit app (UI, prompt, API call)
├── requirements.txt   # Python dependencies
├── .env.example       # Template for environment variables
├── .gitignore
└── README.md


## Limitations and Safety

- *Always review generated SQL before running it.* LLMs can produce incorrect queries or misread an ambiguous question.
- QueryMind does not block statements like DELETE, UPDATE or DROP. Check each query before executing it.
- When you run the output, use a *read-only database user* where possible.
- The model only knows what's in the schema you paste. Include table and column names accurately, and add short comments for unclear columns.
- The SQL dialect isn't specified in the prompt, so the model may default to MySQL-style syntax. Mention your database (e.g. "PostgreSQL") in your question if it matters.
- Your schema and questions are sent to NVIDIA's API. Don't paste anything confidential.

## Roadmap

- [ ] Let the user choose the SQL dialect (MySQL, PostgreSQL, SQLite, SQL Server)
- [ ] Warn on destructive statements (DELETE, DROP, UPDATE)
- [ ] Remember the schema between sessions
- [ ] Explain what each generated query does
- [ ] Optional read-only execution against a connected database


