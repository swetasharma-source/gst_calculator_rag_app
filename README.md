# Multi-Agent GST Calculator 📊

A sophisticated multi-agent system for GST (Goods and Services Tax) calculation and compliance using Google Gemini API.

## System Architecture

### Three Specialized Agents:

**Agent 1: Invoice NLP-to-SQL Converter** 🗂️
- Converts natural language queries about invoices to SQL
- Retrieves structured invoice data from SQLite database
- Handles vendor names, dates, amounts, items, HSN codes

**Agent 2: GST Rules RAG Model** 📚
- Retrieval-Augmented Generation for GST knowledge base
- Vector embeddings for semantic search of GST rules
- Provides applicable GST rates and compliance information
- 15+ GST rules covering all major scenarios

**Agent 3: Orchestrator Agent** 🎯
- Classifies incoming queries (invoice-only, GST-only, or combined)
- Routes queries to appropriate agents
- Aggregates results into coherent responses

## Features

✅ **NLP-to-SQL Conversion** - Natural language invoice queries automatically converted to SQL
✅ **Vector-Based Retrieval** - Semantic search for relevant GST rules
✅ **Intelligent Routing** - Query classification and multi-agent orchestration
✅ **Error Tracking** - Detailed error messages in each cell for debugging
✅ **Interactive Interface** - Execute custom queries using `execute_gst_query()` function
✅ **Jupyter Notebook Format** - Step-by-step execution with visible error outputs

## Setup Instructions

### 1. Get Gemini API Key
- Visit [Google AI Studio](https://aistudio.google.com/app/apikey)
- Create a new API key (free tier available)

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter Notebook
```bash
jupyter notebook notebooks/multi_agent_gst_calculator.ipynb
```

### 4. Configure API Key
Copy `.env.example` to `.env` (or create `.env` manually) in the project root with:
```
GEMINI_API_KEY=your-actual-gemini-api-key-here
```
The notebook loads this variable automatically (via `python-dotenv`).

### 5. Run Cells Sequentially
Execute cells from top to bottom to initialize all agents and test queries.

## Usage Examples

### Example 1: Invoice Data Query
```python
query = "What items did Tech Solutions Ltd invoice us for?"
result = execute_gst_query(query)
```

### Example 2: GST Rules Query
```python
query = "What GST rate applies to software licenses?"
result = execute_gst_query(query)
```

### Example 3: Combined Query
```python
query = "Calculate GST on manufacturing invoices and explain applicable rates"
result = execute_gst_query(query)
```

## Project Structure

```
multi-agent-gst/
├── notebooks/
│   └── multi_agent_gst_calculator.ipynb    # Main notebook with all agents
├── data/
│   └── (for additional invoice/rules data)
├── requirements.txt                         # Python dependencies
└── README.md                                # This file
```

## Cell Breakdown

| Cell | Purpose |
|------|---------|
| 1 | Markdown introduction |
| 2 | Install libraries |
| 3 | Import all dependencies |
| 4 | Setup Gemini API key |
| 5 | Load sample invoices and GST rules |
| 6 | Agent 1 class definition |
| 7 | Agent 2 class definition |
| 8 | Agent 3 class definition |
| 9 | Initialize all agents |
| 10 | User query interface |
| 11-13 | Example query executions |
| 14 | Custom query execution |
| 15 | Results visualization |
| 16 | Interactive query function |
| 17-19 | Comprehensive tests |
| 20 | Performance summary |

## Error Tracking & Debugging

All errors are captured and displayed in cell outputs:
- **Agent 1 Errors**: SQL parsing, database execution issues
- **Agent 2 Errors**: Embedding failures, vector search issues
- **Agent 3 Errors**: Query classification, result aggregation failures

Check the cell output for detailed error messages if something fails.

## Customization

### Add More Invoices
Edit the `SAMPLE_INVOICES` list in Cell 5:
```python
SAMPLE_INVOICES.append({
    "invoice_id": "INV-004",
    "date": "2024-02-15",
    "vendor": "Your Vendor",
    "items": [...],
    "subtotal": 50000,
    "gst_rate": 18
})
```

### Add More GST Rules
Add to the `GST_KNOWLEDGE_BASE` list:
```python
GST_KNOWLEDGE_BASE.append("Your custom GST rule here...")
```

## API Limits

- **Free Tier**: 60 requests/minute, 300 requests/day
- **Embeddings**: Limited API calls for vector creation
- **Token Limits**: ~2 million tokens/month

Optimize by batching queries and caching embeddings if needed.

## Requirements Met

✅ Multi-agent architecture (3 specialized agents)
✅ NLP-to-SQL conversion (Agent 1)
✅ RAG with Vector DB (Agent 2)
✅ Orchestration between agents (Agent 3)
✅ Gemini API integration
✅ Jupyter notebook format for tracking mistakes
✅ Interactive query processing
✅ Error tracking in each cell

## Next Steps

1. Run the notebook cells sequentially
2. Test with provided example queries
3. Create custom invoices/rules as needed
4. Deploy with additional data sources
5. Extend to handle PDF invoice uploads

## Support

For issues:
1. Check cell error outputs first
2. Verify API key is correctly set
3. Ensure all dependencies are installed
4. Check internet connection for API calls

---

**Built with**: Google Gemini API | LangChain | FAISS | Jupyter Notebook

Last Updated: February 2026
