# Quick Start Guide 🚀

## 5-Minute Setup

### Step 1: Get API Key (1 min)
1. Go to https://aistudio.google.com/app/apikey
2. Click "Create API Key"
3. Copy the key

### Step 2: Install & Run (2 min)
```bash
cd c:\Users\HP\Desktop\multi-agent-gst
pip install -r requirements.txt
jupyter notebook notebooks/multi_agent_gst_calculator.ipynb
```

### Step 3: Configure (1 min)
Copy `.env.example` to `.env` (or create a new `.env`) in the project root and add:
```
GEMINI_API_KEY=paste-your-key-here
```
The notebook will load it automatically.

### Step 4: Run Tests (1 min)
Execute cells sequentially from top to bottom.

## System Workflow

```
User Query
    ↓
Agent 3 (Classifier)
    ↓
    ├─→ INVOICE_ONLY? → Agent 1 (SQL)
    ├─→ GST_ONLY? → Agent 2 (RAG)
    └─→ BOTH? → Agent 1 + Agent 2
         ↓
    Agent 3 (Aggregator)
         ↓
    Final Answer
```

## Try These Queries First

1. **"Show all invoices from January 2024"**
   - Tests Agent 1 (Invoice retrieval)

2. **"What is GST rate for software services?"**
   - Tests Agent 2 (GST rules)

3. **"Calculate total GST on all invoices and explain rates"**
   - Tests Agent 3 (Orchestration)

## Common Issues

| Issue | Solution |
|-------|----------|
| "API Key error" | Ensure `.env` has GEMINI_API_KEY=... |
| "Module not found" | Run `pip install -r requirements.txt` |
| "No results" | Check invoice data in Cell 5 |
| "Embedding timeout" | Retry - API rate limit |

## What Each Agent Does

| Agent | Input | Process | Output |
|-------|-------|---------|--------|
| Agent 1 | "Show invoices from vendor X" | NLP→SQL→Query DB | Invoice records |
| Agent 2 | "GST rate for software?" | Vector search rules | GST info |
| Agent 3 | User query | Classify→Route→Aggregate | Final answer |

## Files in Notebook

- **Cell 5**: Sample invoices & GST rules
- **Cell 6-8**: Agent definitions
- **Cell 9**: Initialize agents
- **Cell 10-20**: Test queries & results

## Key Function

```python
# Use this to ask any question
result = execute_gst_query("Your question here")
print(result["final_answer"])
```

## Next: Add Your Data

Edit Cell 5 to add real invoices:
```python
SAMPLE_INVOICES.append({
    "invoice_id": "INV-X",
    "vendor": "Your vendor",
    "items": [...],
    "subtotal": 10000,
    "gst_rate": 18
})
```

---

**Ready? Start with Cell 1 and run sequentially!** ✨
