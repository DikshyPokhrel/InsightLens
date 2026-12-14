# InsightLens — How This Project Works
### A Plain-English Guide for Anyone (No CS Degree Required)

---

## What Does This Project Do?

Imagine you sell a product on Amazon and have **thousands of customer reviews** to read. Reading them all yourself would take days. And searching for keywords like "battery" only finds reviews that use that exact word — it misses reviews that say "it dies too fast" or "doesn't hold a charge."

**InsightLens** solves this. You:
1. Upload a spreadsheet (CSV file) of reviews
2. Type a question in plain English — like *"poor battery life"*
3. The system finds the most relevant reviews, tells you whether customers are happy or unhappy, and gives you a 3-bullet AI summary of what they're saying

That's the whole idea. The tech underneath is what makes it smart.

---

## The Big Picture — What's Inside This Project?

This project has **two parts** that talk to each other:

```
┌─────────────────────────────────────────────────────┐
│  FRONTEND (what you see in the browser)             │
│  Built with: React (a JavaScript tool)              │
│  File location: review-ui/                          │
│                                                     │
│  - Landing page (the welcome screen)                │
│  - Upload your CSV file                             │
│  - Type your query                                  │
│  - See results, charts, AI summary                  │
└───────────────────┬─────────────────────────────────┘
                    │  sends data back and forth
                    │  (like asking a question and
                    │   getting an answer)
┌───────────────────▼─────────────────────────────────┐
│  BACKEND (the brain — hidden from the user)         │
│  Built with: Python + FastAPI                       │
│  File location: backend/                            │
│                                                     │
│  - Reads and understands your CSV                   │
│  - Runs the AI search                               │
│  - Runs sentiment analysis                          │
│  - Calls LLaMA 3 (an AI) to write a summary        │
└─────────────────────────────────────────────────────┘
```

Think of it like a restaurant:
- The **frontend** is the menu, the tables, and the waiter
- The **backend** is the kitchen where all the cooking (computing) happens
- The customer (you) never sees the kitchen, but that's where the magic is

---

## Step 1 — What Happens When You Upload a CSV?

A CSV file is just a spreadsheet saved as plain text. For example:

```
Review Text, Product Name
"Great product, love it!", Phone A
"Battery dies in 2 hours", Phone A
"Arrived broken", Phone B
```

When you click **Upload & Index**, the backend does 4 things:

### 1a. Read the File
Python uses a library called **pandas** to read the CSV. Pandas is like Excel for Python — it can read thousands of rows instantly.

### 1b. Auto-Detect the Columns
Your CSV might call the column `review` or `Review Text` or `customer_feedback` — the system figures it out automatically. It looks at all column names and picks the one that best matches a review column.

### 1c. Turn Reviews Into Numbers (Embeddings)
This is the core AI step. A computer can't "understand" words, so we convert each review into a list of **384 numbers** that represent its *meaning*.

```
"The battery dies fast"   →  [0.12, -0.34, 0.87, 0.02, ...]  (384 numbers)
"It doesn't hold charge"  →  [0.11, -0.31, 0.85, 0.01, ...]  (very similar!)
"Great packaging"         →  [-0.45, 0.92, -0.12, 0.76, ...]  (very different)
```

The model that does this is called **SentenceTransformer** (`all-MiniLM-L6-v2`). It was trained by researchers to map similar meanings to similar numbers.

> **Simple analogy:** Think of each review as a point on a map. Reviews with similar meanings are placed close together on the map. When you search for something, we just find the closest points.

### 1d. Build a FAISS Index
Now that we have all reviews as numbers (vectors), we load them into **FAISS** — a tool built by Meta (Facebook) that can search through millions of vectors in milliseconds.

FAISS organizes the vectors so that finding the closest ones is lightning fast — like a GPS for meanings.

After all this, the system says: *"Dataset ready — 1,842 reviews indexed."*

---

## Step 2 — What Happens When You Search?

You type: `"poor delivery experience"`

The backend does the following:

### 2a. Embed the Query
Your search text is also converted into 384 numbers, using the same model. So `"poor delivery experience"` becomes a vector too.

### 2b. FAISS Search — Find Similar Reviews
FAISS compares your query vector to all the review vectors and returns the **45 most similar ones** (measured by how close they are on the number-map).

This is **semantic search** — it finds reviews about slow shipping, bad couriers, damaged packages — even if they don't say "delivery."

### 2c. Sentiment Analysis — Is the Query Positive or Negative?
The system uses a second AI model called **DistilBERT** to decide if your query has a *positive* or *negative* tone.

- `"poor delivery"` → NEGATIVE (you're asking about complaints)
- `"great quality"` → POSITIVE (you're asking about praise)

Then each of the 45 retrieved reviews is also scored. Only reviews that *match your tone* are shown (up to 5). This filters out the noise.

> **Why does this matter?** If you search for "delivery problems", you don't want to see reviews that say "delivery was perfect." Sentiment matching surfaces the right reviews.

### 2d. LLM Summary — LLaMA 3 Writes the Insights
The 5 best reviews are sent to **LLaMA 3** — a large language model (similar to ChatGPT, made by Meta).

LLaMA 3 receives a prompt like this:
```
System: You analyze customer reviews and extract key insights.
User: Analyze these reviews and give 3 clear bullet points of the main issues:

[Review 1 text]
[Review 2 text]
[Review 3 text]
...
```

It then returns something like:
```
• **Slow delivery**: Multiple customers report waiting 10+ days...
• **Damaged packaging**: Several reviews mention broken items on arrival...
• **No tracking updates**: Customers frustrated by lack of communication...
```

This is called **RAG (Retrieval-Augmented Generation)**. Instead of asking the AI to guess, we first *retrieve* real reviews, then ask the AI to *generate* a summary based on them. This keeps the summary grounded in actual customer words.

### 2e. Analytics
While doing all of the above, the system counts:
- How many of the 45 retrieved reviews were POSITIVE
- How many were NEGATIVE
- Calculates percentages
- Gives a business label: "High potential for increased sales" / "Moderate" / "Risk of poor sales"

---

## The Files — What Each One Does

```
InsightLens/
│
├── backend/
│   ├── app.py        ← The "front desk" of the backend. Receives requests
│   │                    from the browser (upload CSV, search query)
│   │                    and sends back responses.
│   │
│   ├── model.py      ← The actual AI engine. Contains:
│   │                    - SentenceTransformer (turns text into vectors)
│   │                    - FAISS (searches vectors)
│   │                    - DistilBERT (sentiment analysis)
│   │                    - LLaMA 3 caller (gets LLM summary)
│   │                    - All the pipeline logic
│   │
│   └── requirements.txt  ← List of Python libraries to install
│
└── review-ui/
    └── src/
        ├── App.jsx           ← Decides which page to show (home or analyzer)
        ├── components/
        │   ├── LandingPage.jsx  ← The welcome screen
        │   ├── AnalyzerPage.jsx ← Upload + search + results (the main page)
        │   ├── ResultCard.jsx   ← Shows one review with a colour-coded badge
        │   └── SummaryCard.jsx  ← Shows one AI bullet point as a card
        └── utils/
            └── parser.js        ← Converts LLaMA's text output into cards
```

---

## Key Technologies Explained Simply

### Python
A programming language. Very popular for AI/data science because it has thousands of ready-made tools (libraries).

### FastAPI
A Python tool that lets you build a web server quickly. It listens for requests from the browser and sends back results. It automatically creates a documentation page at `/docs`.

### React
A JavaScript tool for building user interfaces. Instead of writing plain HTML for every page, you write reusable "components" (like `ResultCard.jsx`) that React assembles into pages.

### SentenceTransformer (all-MiniLM-L6-v2)
A pre-trained AI model that converts any text into 384 numbers (a "vector") that captures meaning. "Pre-trained" means researchers already trained it on millions of sentences — we just download and use it.

### FAISS
Facebook AI Similarity Search. Given a query vector, it finds the closest vectors in a database — extremely fast, even with millions of entries. `IndexFlatL2` means it uses exact L2 (Euclidean) distance — no shortcuts, full accuracy.

### DistilBERT
A smaller, faster version of BERT (a Google AI model). Fine-tuned to classify text as POSITIVE or NEGATIVE. Used here twice: once for the query, once for each retrieved review.

### LLaMA 3
Meta's large language model. We access it via **OpenRouter** (a website that provides API access to many AI models). We send it a prompt with real reviews and it writes a summary. The OpenRouter API key goes in your `.env` file.

### CORS
Cross-Origin Resource Sharing. A browser security rule. The backend has CORS enabled so the React app (running on port 5173) can talk to FastAPI (running on port 8000) without being blocked.

### Pydantic
A Python library that validates incoming data automatically. When the browser sends a search request, Pydantic checks that it has a `query` field, that it's a string, and that it's not blank — before the AI pipeline even runs.

### `.env` File
A file that stores secret values (like API keys) outside your code. The `.gitignore` file ensures this is never accidentally uploaded to GitHub.

---

## The RAG Pattern (Retrieval-Augmented Generation)

This is a popular AI design pattern. The name sounds complicated but the idea is simple:

**Problem:** If you ask LLaMA 3 "what do customers think about our delivery?", it has no idea — it has never seen your reviews.

**RAG solution:**
1. **Retrieve** — FAISS finds the most relevant reviews from your dataset
2. **Augment** — Those reviews are added into the AI's prompt as context
3. **Generate** — LLaMA 3 reads those real reviews and writes a summary

Without step 1, the AI would hallucinate (make things up). With step 1, it only summarizes real reviews from your data.

---

## How It All Connects — The Full Journey

```
You open the browser
        ↓
LandingPage.jsx shows the welcome screen
        ↓
You click "Get Started"
        ↓
AnalyzerPage.jsx loads
        ↓
You choose a CSV file and click "Upload & Index"
        ↓
Browser sends CSV bytes to FastAPI (POST /upload)
        ↓
app.py receives the file → calls load_custom_dataset()
        ↓
pandas reads the CSV → model detects columns
        ↓
SentenceTransformer encodes every review → 384 numbers each
        ↓
FAISS index is built from those numbers
        ↓
Backend replies: { review_count: 1842, products: [...] }
        ↓
AnalyzerPage.jsx shows "Dataset ready — 1,842 reviews indexed ✓"
        ↓
You type "poor delivery" and click "Analyze Reviews"
        ↓
Browser sends POST /search { query: "poor delivery" }
        ↓
app.py receives it → calls search_and_summarize()
        ↓
"poor delivery" → SentenceTransformer → 384 numbers
        ↓
FAISS searches: 45 most similar reviews retrieved
        ↓
DistilBERT classifies query: NEGATIVE
        ↓
Each of 45 reviews is classified → keep negative ones (up to 5)
        ↓
5 reviews sent to LLaMA 3 via OpenRouter → 3 bullet summary
        ↓
Analytics computed: 73% negative → "Risk of poor sales"
        ↓
Backend replies: { reviews: [...], summary: "...", analytics: {...} }
        ↓
AnalyzerPage.jsx renders:
   - Sentiment bar (red/green)
   - Analytics card (percentages + insight)
   - SummaryCard × 3 (AI bullets)
   - ResultCard × 5 (individual reviews with badges)
```

---

## Why Does the App Take 20–60 Seconds to Start?

When the backend server starts, it downloads and loads two AI models into memory:
- **SentenceTransformer**: ~91 MB download, takes ~10–20 seconds to load
- **DistilBERT**: ~268 MB download, takes ~15–30 seconds to load

This only happens **once** when you run `uvicorn app:app`. After that, searches are fast because the models stay in memory.

---

## Common Questions

**Q: Why not just use keywords to search?**
Keyword search only finds reviews that use the exact same words. Semantic search understands meaning. `"battery dies fast"` and `"doesn't hold a charge"` have no words in common, but semantic search knows they mean the same thing.

**Q: What is an API?**
API stands for Application Programming Interface. It's how two programs talk to each other. When the React frontend wants results, it sends an API request to FastAPI (like sending a letter). FastAPI processes it and sends a response (like a letter back).

**Q: Why do we need an API key for LLaMA 3?**
LLaMA 3 runs on powerful servers that cost money to run. OpenRouter provides access to these servers. The API key is your identity — it lets OpenRouter track usage and charge accordingly (there's a free tier).

**Q: What happens if I upload a new CSV?**
The old dataset is completely replaced. The new embeddings and FAISS index overwrite the old ones in memory.

**Q: Can multiple people use the app at the same time?**
The current setup stores one dataset at a time (shared memory). Two users uploading different CSVs simultaneously would overwrite each other. This is listed as a known limitation — multi-user sessions would require per-user storage.

---

## Summary — What Makes This Project "AI"?

| Component | What it does | Why it's AI |
|---|---|---|
| SentenceTransformer | Converts text to vectors | A neural network that learned text meaning from millions of examples |
| FAISS | Searches vectors | Math (not AI itself, but enables AI-powered search) |
| DistilBERT | Classifies sentiment | A transformer neural network fine-tuned on labelled review data |
| LLaMA 3 | Writes summaries | A large language model with 8 billion parameters |

Together, they form a pipeline that understands language, finds meaning, judges emotion, and writes summaries — all from your data, with no manual work.

---

*This document was written to explain InsightLens to anyone curious about how it works — no programming experience required.*
