# AI Assistant Guide - Ask AI Paul Graham

**Version:** 1.0
**Last Updated:** November 17, 2025
**Target Audience:** AI Coding Assistants (Claude, GPT-4, etc.)

This document provides comprehensive guidance for AI assistants working on this codebase. It covers architecture, conventions, patterns, and best practices specific to this project.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture & Design Patterns](#architecture--design-patterns)
3. [Codebase Structure](#codebase-structure)
4. [Development Workflow](#development-workflow)
5. [Coding Conventions](#coding-conventions)
6. [PocketFlow Framework Guide](#pocketflow-framework-guide)
7. [Common Tasks](#common-tasks)
8. [Testing Strategy](#testing-strategy)
9. [Deployment](#deployment)
10. [Troubleshooting](#troubleshooting)

---

## Project Overview

### What This Project Is

**Ask AI Paul Graham** is a RAG (Retrieval Augmented Generation) application that allows users to query 354 Paul Graham essays and receive responses in his distinctive writing style.

**Key Characteristics:**
- Built with PocketFlow (100-line LLM framework)
- Production-ready with live deployment
- Educational showcase/tutorial project
- Emphasis on simplicity and clarity

### Technology Stack Summary

```yaml
Core Framework: PocketFlow (>=0.0.1)
LLM Provider: Anthropic Claude 3.7 Sonnet via Vertex AI
Embeddings: Google Vertex AI text-embedding-005
Vector DB: FAISS (CPU version)
TTS: Google Cloud Text-to-Speech
Web Framework: Streamlit
Language: Python 3.8+
```

### Project Goals

1. **Educational**: Teach RAG implementation and PocketFlow usage
2. **Functional**: Provide working Paul Graham Q&A system
3. **Simple**: Keep code minimal and readable
4. **Fast**: Build production apps in under an hour

---

## Architecture & Design Patterns

### Core Design Patterns

#### 1. RAG (Retrieval Augmented Generation)

**Pattern:** retrieve → evaluate → synthesize

```python
# Flow:
Query → Embedding → Vector Search → Chunk Evaluation → Response Synthesis
```

**Key Implementation:**
- Semantic search via FAISS
- LLM-based relevance evaluation
- Context-aware response generation

#### 2. Two-Phase Processing

**Phase 1: Offline (One-time)**
```
Essays → Chunks → Embeddings → FAISS Index → Disk Storage
```

**Phase 2: Online (Per Query)**
```
Query → Validation → Search → Evaluation → Synthesis → TTS
```

**Rationale:**
- Expensive operations (embeddings) done once
- Fast query processing with pre-built index
- Clear separation of concerns

#### 3. Map-Reduce with BatchNode

**Pattern:** Parallel processing of independent items

```python
class ChunkTextNode(BatchNode):
    def prep(self, shared):
        # Return list of items to process
        return [(essay_item, metadata) for essay_item in essays.items()]

    def exec(self, inputs):
        # Process single item (runs in parallel)
        essay_item, metadata_df = inputs
        # ... process one essay ...
        return chunks

    def post(self, shared, prep_res, exec_res_list):
        # Aggregate results
        all_chunks = [chunk for chunks_list in exec_res_list for chunk in chunks_list]
        shared["chunks"] = all_chunks
```

**Use Cases:**
- Essay chunking (each essay processed independently)
- Embedding generation (each chunk processed independently)
- Chunk evaluation (each chunk evaluated independently)

#### 4. Structured Output Parsing

**Pattern:** YAML-based LLM responses with validation

```python
# Prompt includes YAML template
prompt = f"""
Return your analysis in YAML format:
```yaml
is_valid: true/false
reason: "Brief explanation"
```
"""

response = call_llm(prompt)

# Extract and validate
yaml_content = response.split("```yaml")[1].split("```")[0].strip()
result = yaml.safe_load(yaml_content)

# Assert expected fields
assert "is_valid" in result, "Missing is_valid field"
assert isinstance(result["is_valid"], bool), "is_valid must be boolean"
```

**Benefits:**
- Structured, parseable outputs
- Clear validation points
- Easy debugging

#### 5. Caching Strategy

**Multi-layer caching:**

1. **LLM Call Cache** (LRU, 1000 entries)
   ```python
   @lru_cache(maxsize=1000)
   def call_llm(prompt: str) -> str:
   ```

2. **TTS File Cache** (MD5-based)
   ```python
   audio_hash = hashlib.md5(text.encode()).hexdigest()
   audio_path = f"audio_cache/{audio_hash}.wav"
   ```

3. **Startup Resource Cache**
   ```python
   # Load once at startup
   faiss_index = load_index("output/essay_index.faiss")
   chunk_metadata = json.load("output/chunk_metadata.json")
   ```

### System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Web Interface (Streamlit)               │
│                     CLI Interface (main.py)                 │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                   Online Flow (flow.py)                      │
│  VerifyQuery → ProcessQuery → Retrieve → Evaluate           │
│              → Synthesize → TextToSpeech                     │
└─────────────────────┬───────────────────────────────────────┘
                      │
          ┌───────────┴───────────┐
          ▼                       ▼
┌──────────────────┐    ┌──────────────────┐
│  FAISS Index     │    │  Chunk Metadata  │
│  (Pre-built)     │    │  (Pre-built)     │
└──────────────────┘    └──────────────────┘
          ▲                       ▲
          │                       │
          └───────────┬───────────┘
                      │
┌─────────────────────────────────────────────────────────────┐
│                 Offline Flow (offline_processing.py)         │
│  LoadEssays → ChunkText → GenerateEmbeddings                │
│           → StoreIndex → StoreMetadata                       │
└─────────────────────────────────────────────────────────────┘
                      ▲
                      │
              ┌───────┴────────┐
              ▼                ▼
      ┌──────────┐      ┌──────────┐
      │  Essays  │      │ meta.csv │
      │  (354)   │      │          │
      └──────────┘      └──────────┘
```

---

## Codebase Structure

### File Organization

```
PocketFlow-Tutorial-AI-Paul-Graham/
├── Core Application
│   ├── flow.py                  # PocketFlow node definitions (CRITICAL)
│   ├── main.py                  # CLI interface
│   ├── app.py                   # Streamlit web interface
│   └── offline_processing.py    # Index generation script
│
├── Utilities (utils/)
│   ├── call_llm.py             # LLM wrapper with caching
│   ├── embedding.py            # Vertex AI embeddings
│   ├── vector_search.py        # FAISS operations
│   ├── text_chunker.py         # Text chunking logic
│   ├── text_to_speech.py       # Google Cloud TTS
│   └── data_loader.py          # Essay/metadata loading
│
├── Data
│   ├── data/                   # 354 essay text files
│   ├── meta.csv                # Essay metadata
│   └── output/                 # Generated artifacts
│       ├── essay_index.faiss   # Vector index
│       └── chunk_metadata.json # Chunk text + metadata
│
├── Configuration
│   ├── requirements.txt        # Python dependencies
│   ├── .gitignore             # Git ignore patterns
│   └── .cursorrules           # AI assistant guidelines
│
└── Documentation
    ├── README.md              # Project overview
    ├── docs/design.md         # Design document
    ├── UPDATES.md             # Status report
    └── CLAUDE.md              # This file
```

### Critical Files to Understand

#### 1. flow.py (458 lines) - **MOST IMPORTANT**

**Purpose:** Defines all PocketFlow nodes and flows

**Structure:**
```python
# Offline Processing Nodes (Lines 25-142)
- LoadEssaysNode
- ChunkTextNode (BatchNode)
- GenerateEmbeddingsNode (BatchNode)
- StoreIndexNode
- StoreMetadataNode

# Online Processing Nodes (Lines 145-424)
- VerifyQueryNode (conditional routing)
- ProcessQueryNode
- RetrieveChunksNode
- EvaluateChunksNode (BatchNode)
- SynthesizeResponseNode
- TextToSpeechNode

# Flow Definitions (Lines 427-458)
- offline_flow
- online_flow
```

**When to modify:**
- Adding/removing processing steps
- Changing node logic
- Modifying data flow
- Adjusting LLM prompts

#### 2. utils/call_llm.py (22 lines) - **CRITICAL**

**Purpose:** LLM API wrapper with caching

**Key Features:**
- LRU cache (1000 entries)
- Anthropic Claude via Vertex AI
- Environment variable configuration

**When to modify:**
- Changing LLM provider
- Adjusting cache size
- Adding retry logic
- Changing model version

#### 3. utils/vector_search.py (148 lines)

**Purpose:** FAISS vector database operations

**Key Functions:**
```python
create_index(vectors)     # Create FAISS IndexFlatIP
search_index(query, index, top_k)  # Find similar vectors
save_index(index, path)   # Persist to disk
load_index(path)          # Load from disk
```

**Important:** All vectors are L2-normalized for cosine similarity

#### 4. app.py (316 lines)

**Purpose:** Streamlit web interface

**Key Sections:**
- Lines 58-86: System initialization
- Lines 102-190: UI layout and form
- Lines 192-248: Query processing
- Lines 250-295: Response display

**When to modify:**
- Changing UI layout
- Adding new features
- Modifying user experience
- Adjusting styling

### Data Flow

#### Offline Processing Data Structure

```python
offline_data = {
    # Input
    "data_dir": "data/",
    "meta_csv": "meta.csv",

    # Loaded
    "essays": {essay_id: text_content},
    "metadata": pandas.DataFrame,

    # Processed
    "chunks": [
        {
            "id": "essay_id_chunk_n",
            "text": "chunk content",
            "essay_id": "essay_id",
            "position": n,
            "title": "Essay Title",
            "date": "date"
        }
    ],

    # Generated
    "embeddings": numpy.ndarray,  # Shape: (num_chunks, 768)
    "chunk_metadata": list,        # Chunks with metadata

    # Output paths
    "faiss_index_path": "output/essay_index.faiss",
    "metadata_path": "output/chunk_metadata.json"
}
```

#### Online Processing Data Structure

```python
system_data = {
    # System resources (loaded at startup)
    "faiss_index": faiss.Index,
    "chunk_metadata": [
        {
            "id": "essay_id_chunk_n",
            "essay_id": "essay_id",
            "title": "Essay Title",
            "date": "date",
            "text": "chunk content"  # Full text included
        }
    ],

    # Query-specific (per request)
    "query": "user question",
    "is_valid_query": bool,
    "rejection_reason": str,  # If invalid
    "query_embedding": np.ndarray,

    # Retrieved chunks
    "retrieved_chunks": [
        {
            "text": "chunk text",
            "metadata": {...},
            "score": float  # Similarity score
        }
    ],

    # Evaluated chunks
    "relevant_chunks": [
        {
            "text": "chunk text",
            "metadata": {...},
            "score": float,
            "is_relevant": bool,
            "relevance_explanation": str
        }
    ],

    # Final output
    "final_response": {
        "content": str,
        "metadata": {"source_count": int}
    },
    "audio_file_hash": str  # MD5 hash
}
```

---

## Development Workflow

### Setting Up Development Environment

#### 1. Initial Setup

```bash
# Clone repository
git clone <repo-url>
cd PocketFlow-Tutorial-AI-Paul-Graham

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set up environment variables
cp .env.example .env  # Create if doesn't exist
# Edit .env with your configuration
```

#### 2. Required Environment Variables

```bash
# .env file
ANTHROPIC_REGION=us-east5
ANTHROPIC_PROJECT_ID=your-gcp-project-id

# Optional
AUDIO_CACHE_DIR=audio_cache
OUTPUT_DIR=output
DATA_DIR=data
META_CSV=meta.csv
```

#### 3. Google Cloud Setup

```bash
# Install gcloud CLI
# https://cloud.google.com/sdk/docs/install

# Authenticate
gcloud auth login
gcloud auth application-default login

# Set project
gcloud config set project YOUR_PROJECT_ID

# Enable required APIs
gcloud services enable aiplatform.googleapis.com
gcloud services enable texttospeech.googleapis.com
```

### Development Workflow

#### Standard Workflow

```bash
# 1. Create feature branch
git checkout -b feature/your-feature-name

# 2. Make changes
# Edit files...

# 3. Test changes
python main.py  # Test CLI
streamlit run app.py  # Test web interface

# 4. If data changes, regenerate index
python offline_processing.py

# 5. Commit changes
git add .
git commit -m "Description of changes"

# 6. Push to remote
git push -u origin feature/your-feature-name

# 7. Create pull request
# Use GitHub interface
```

#### Running Tests

```bash
# Currently no tests - this is a gap
# Recommended to add pytest tests

# Future:
pytest tests/
pytest tests/test_utils.py -v
pytest tests/test_nodes.py -v
```

### Making Changes

#### Adding a New Node

```python
# 1. Define the node in flow.py
class MyNewNode(Node):
    def prep(self, shared):
        # Extract inputs from shared store
        return shared["input_key"]

    def exec(self, inputs):
        # Process inputs (pure logic, no I/O)
        result = process(inputs)
        return result

    def post(self, shared, prep_res, exec_res):
        # Store results in shared store
        shared["output_key"] = exec_res
        return "default"  # Or conditional routing

# 2. Connect to flow
previous_node >> my_new_node >> next_node

# 3. Update flow definition
# Make sure it's in the right sequence

# 4. Test thoroughly
```

#### Modifying an LLM Prompt

```python
# 1. Locate the node (usually in flow.py)
# Example: SynthesizeResponseNode.exec()

# 2. Update the prompt template
prompt = f"""
You are Paul Graham.
[Your new instructions here]

QUESTION: {query}

YOUR KNOWLEDGE BASE:
{formatted_chunks}

[Your output format here]
"""

# 3. Test with various queries
# 4. Monitor for regression in response quality
```

#### Changing Configuration

```python
# CURRENT (hard-coded):
top_k = 5  # In RetrieveChunksNode

# RECOMMENDED (config file):
# 1. Create config.yaml
vector_search:
  top_k: 5
  similarity_threshold: 0.7

chunking:
  chunk_size: 2000
  overlap: 500

# 2. Load in code
import yaml
with open("config.yaml") as f:
    config = yaml.safe_load(f)

# 3. Use config values
top_k = config["vector_search"]["top_k"]
```

---

## Coding Conventions

### Python Style

#### Follow PEP 8 with these specifics:

```python
# Imports: standard → third-party → local
import os
import json
from typing import List, Dict

import numpy as np
import pandas as pd

from utils.call_llm import call_llm
from utils.vector_search import search_index

# Line length: 100 characters (not strict 79)
# Use descriptive variable names
chunks = []  # Good
c = []       # Bad

# Type hints for function signatures
def process_query(query: str, index: faiss.Index) -> List[Dict]:
    pass

# Docstrings for public functions
def create_index(vectors: np.ndarray) -> faiss.Index:
    """Create a FAISS index from vectors.

    Args:
        vectors: Array of vectors to index (float32 type)

    Returns:
        The created FAISS index
    """
    pass
```

### Logging Conventions

```python
import logging

# Configure at module level
logger = logging.getLogger(__name__)

# Use appropriate levels
logger.debug("Detailed info for debugging")
logger.info("Normal operation events")
logger.warning("Warning but recoverable")
logger.error("Error that needs attention")

# Include context in logs
logger.info(f"Processing query: '{query[:50]}...'")
logger.debug(f"ChunkTextNode: Essay {essay_id} split into {len(chunks)} chunks")

# Log exceptions with stack traces
try:
    result = process()
except Exception as e:
    logger.error(f"Failed to process: {e}", exc_info=True)
    raise
```

### Error Handling Patterns

```python
# Pattern 1: Fail fast with clear messages
def load_index(path: str) -> faiss.Index:
    if not os.path.exists(path):
        raise FileNotFoundError(f"Index file not found: {path}")
    return faiss.read_index(path)

# Pattern 2: Retry with exponential backoff
import time

def call_api_with_retry(func, max_retries=3):
    for attempt in range(max_retries):
        try:
            return func()
        except APIError as e:
            if attempt < max_retries - 1:
                wait = 2 ** attempt
                logger.warning(f"Retry {attempt+1}/{max_retries} after {wait}s")
                time.sleep(wait)
            else:
                logger.error(f"Failed after {max_retries} attempts")
                raise

# Pattern 3: Graceful degradation
def get_response_with_fallback(query: str) -> str:
    try:
        return synthesize_response(query)
    except Exception as e:
        logger.error(f"Synthesis failed: {e}")
        return "I apologize, but I'm having trouble generating a response right now."
```

### Node Implementation Pattern

```python
class StandardNode(Node):
    """Template for standard node implementation."""

    def prep(self, shared):
        """Extract inputs from shared store.

        This method should:
        - Only read from shared store
        - Not modify shared store
        - Return inputs for exec()
        - Be fast (no heavy computation)
        """
        logger.info("NodeName: Preparing...")
        return shared["input_key_1"], shared["input_key_2"]

    def exec(self, inputs):
        """Process inputs (pure computation).

        This method should:
        - Be stateless (no shared state access)
        - Contain all business logic
        - Not perform I/O (except API calls)
        - Return results for post()
        """
        input1, input2 = inputs
        logger.info(f"NodeName: Processing {input1}")

        # Main logic here
        result = process(input1, input2)

        return result

    def post(self, shared, prep_res, exec_res):
        """Store results in shared store.

        This method should:
        - Only write to shared store
        - Update any necessary state
        - Return routing decision
        - Be fast (no heavy computation)
        """
        shared["output_key"] = exec_res
        logger.info(f"NodeName: Stored {len(exec_res)} results")
        return "default"  # or conditional: "valid"/"invalid"
```

### BatchNode Implementation Pattern

```python
class StandardBatchNode(BatchNode):
    """Template for batch node implementation."""

    def prep(self, shared):
        """Return list of items to process in parallel.

        Each item will be passed to exec() independently.
        """
        logger.info(f"BatchNodeName: Preparing {len(shared['items'])} items")
        return shared["items"]

    def exec(self, item):
        """Process a single item (runs in parallel).

        This method will be called once per item.
        Should be stateless and independent.
        """
        logger.debug(f"BatchNodeName: Processing item {item['id']}")
        result = process_item(item)
        return result

    def post(self, shared, prep_res, exec_res_list):
        """Aggregate results from all exec() calls.

        exec_res_list contains results in same order as prep() items.
        """
        shared["results"] = exec_res_list
        logger.info(f"BatchNodeName: Processed {len(exec_res_list)} items")
        return "default"
```

---

## PocketFlow Framework Guide

### Core Concepts

#### 1. Nodes

**Definition:** A node is a unit of computation with three methods:

```python
class Node:
    def prep(self, shared):
        """Data access: Read from shared store"""
        pass

    def exec(self, inputs):
        """Computation: Pure business logic"""
        pass

    def post(self, shared, prep_res, exec_res):
        """Data access: Write to shared store"""
        pass
```

**Key Principles:**
- **Separation of concerns**: I/O (prep/post) vs logic (exec)
- **Stateless exec()**: No shared state access
- **Single responsibility**: Each node does one thing

#### 2. BatchNode

**Purpose:** Process multiple items in parallel

```python
class BatchNode(Node):
    def prep(self, shared):
        """Return list of items"""
        return [item1, item2, item3]

    def exec(self, item):
        """Process one item (called multiple times)"""
        return process(item)

    def post(self, shared, prep_res, exec_res_list):
        """exec_res_list = [result1, result2, result3]"""
        shared["results"] = exec_res_list
```

**When to use:**
- Independent items (no dependencies)
- CPU-bound or I/O-bound operations
- Map-reduce patterns

#### 3. Shared Store

**Purpose:** Pass data between nodes

```python
# Initialize shared store
shared = {
    "query": "user question",
    "faiss_index": index,
    "chunk_metadata": metadata
}

# Nodes read and write to it
class MyNode(Node):
    def prep(self, shared):
        return shared["query"]  # Read

    def post(self, shared, prep_res, exec_res):
        shared["result"] = exec_res  # Write
```

**Best Practices:**
- Use descriptive keys
- Document expected structure
- Don't mutate complex objects (create new)

#### 4. Flow

**Definition:** Connects nodes into a pipeline

```python
# Create nodes
node1 = Node1()
node2 = Node2()
node3 = Node3()

# Connect nodes
node1 >> node2 >> node3

# Create flow
flow = Flow(start=node1)

# Run flow
flow.run(shared)
```

#### 5. Conditional Routing

**Purpose:** Route to different nodes based on conditions

```python
class DecisionNode(Node):
    def post(self, shared, prep_res, exec_res):
        if exec_res:
            return "valid"
        else:
            return "invalid"

# Connect with conditions
decision_node - "valid" >> success_node
decision_node - "invalid" >> failure_node
```

**Example in this project:**
```python
verify_query - "valid" >> process_query
verify_query - "invalid" >> text_to_speech
```

### Common PocketFlow Patterns

#### Pattern 1: Sequential Processing

```python
# A → B → C → D
nodeA >> nodeB >> nodeC >> nodeD
flow = Flow(start=nodeA)
```

#### Pattern 2: Conditional Branching

```python
# A → B → {C or D} → E
nodeA >> nodeB
nodeB - "condition1" >> nodeC >> nodeE
nodeB - "condition2" >> nodeD >> nodeE
flow = Flow(start=nodeA)
```

#### Pattern 3: Parallel Processing

```python
# A → B(batch) → C
class B(BatchNode):
    def prep(self, shared):
        return shared["items"]  # List of items

    def exec(self, item):
        return process(item)  # Process one item

nodeA >> nodeB >> nodeC
flow = Flow(start=nodeA)
```

#### Pattern 4: Map-Reduce

```python
# A → B(map) → C(reduce)
class B(BatchNode):  # Map
    def exec(self, item):
        return transform(item)

class C(Node):  # Reduce
    def exec(self, items):
        return aggregate(items)
```

### PocketFlow Anti-Patterns

❌ **Don't access shared store in exec()**
```python
# BAD
def exec(self, inputs):
    index = self.shared["faiss_index"]  # Error!

# GOOD
def prep(self, shared):
    return shared["faiss_index"]

def exec(self, inputs):
    index = inputs
```

❌ **Don't do heavy computation in prep/post**
```python
# BAD
def prep(self, shared):
    embeddings = generate_embeddings(shared["texts"])  # Slow!
    return embeddings

# GOOD
def prep(self, shared):
    return shared["texts"]  # Fast

def exec(self, texts):
    embeddings = generate_embeddings(texts)  # Computation here
    return embeddings
```

❌ **Don't mutate inputs in exec()**
```python
# BAD
def exec(self, items):
    items.append(new_item)  # Mutates input!
    return items

# GOOD
def exec(self, items):
    return items + [new_item]  # New list
```

❌ **Don't use BatchNode for sequential operations**
```python
# BAD
class ProcessNode(BatchNode):
    def exec(self, item):
        # Each item depends on previous result
        return process(item, previous_result)  # Can't do this!

# GOOD
class ProcessNode(Node):
    def exec(self, items):
        results = []
        for item in items:
            result = process(item, previous_result)
            results.append(result)
        return results
```

---

## Common Tasks

### Task 1: Add a New Utility Function

```python
# 1. Create file in utils/
# utils/my_utility.py

def my_function(input: str) -> str:
    """Brief description.

    Args:
        input: Description

    Returns:
        Description
    """
    # Implementation
    return result

# 2. Add tests (if test suite exists)
# tests/test_my_utility.py

def test_my_function():
    result = my_function("test")
    assert result == "expected"

# 3. Import in flow.py
from utils.my_utility import my_function

# 4. Use in nodes
class MyNode(Node):
    def exec(self, inputs):
        return my_function(inputs)
```

### Task 2: Change LLM Model

```python
# File: utils/call_llm.py

# Before:
model="claude-3-7-sonnet@20250219"

# After:
model="claude-3-5-haiku@20241022"  # Faster, cheaper

# OR use environment variable:
model=os.getenv("ANTHROPIC_MODEL", "claude-3-7-sonnet@20250219")
```

### Task 3: Adjust Chunking Parameters

```python
# File: utils/text_chunker.py

# Before:
def chunk_text(text: str, chunk_size=2000, overlap=500):

# After:
def chunk_text(text: str, chunk_size=1500, overlap=300):

# Then regenerate index:
python offline_processing.py
```

### Task 4: Add New Query Validation Rule

```python
# File: flow.py, VerifyQueryNode.exec()

# Update prompt:
prompt = f"""Determine if the following user query is related to topics
Paul Graham writes about, such as startups, entrepreneurship, programming,
technology, YCombinator, or personal development.

ADDITIONAL RULES:
- Reject queries about politics
- Reject queries about medical advice
- Reject queries about financial advice

User query: "{query}"
...
"""
```

### Task 5: Change Number of Retrieved Chunks

```python
# File: flow.py, RetrieveChunksNode.exec()

# Before:
scores, indices = search_index(query_embedding, faiss_index, top_k=5)

# After:
scores, indices = search_index(query_embedding, faiss_index, top_k=3)

# Note: This affects:
# - Number of LLM calls in EvaluateChunksNode (3 vs 5)
# - Query cost (lower)
# - Response quality (potentially lower)
```

### Task 6: Add New Essay

```python
# 1. Add essay file
# data/355.txt
"""
Essay content here...
"""

# 2. Update meta.csv
# Add row:
# 355,http://paulgraham.com/new-essay.html,New Essay Title

# 3. Regenerate index
python offline_processing.py

# 4. Restart application
# Web: Stop and restart streamlit
# CLI: Restart will auto-reload
```

### Task 7: Add Logging to a Node

```python
# Add at top of flow.py if not present
import logging
logger = logging.getLogger(__name__)

# Add to node methods
class MyNode(Node):
    def prep(self, shared):
        logger.info("MyNode: Starting preparation")
        result = shared["input"]
        logger.debug(f"MyNode: Loaded {len(result)} items")
        return result

    def exec(self, inputs):
        logger.info(f"MyNode: Processing {len(inputs)} inputs")
        # ... process ...
        logger.debug(f"MyNode: Generated {len(results)} results")
        return results

    def post(self, shared, prep_res, exec_res):
        shared["output"] = exec_res
        logger.info(f"MyNode: Completed with {len(exec_res)} results")
        return "default"
```

### Task 8: Add Error Handling to API Calls

```python
# File: utils/call_llm.py

import time
from anthropic import AnthropicVertex, APIError

def call_llm(prompt: str, max_retries: int = 3) -> str:
    """Call LLM with retry logic."""

    for attempt in range(max_retries):
        try:
            client = AnthropicVertex(
                region=os.getenv("ANTHROPIC_REGION", "us-east5"),
                project_id=os.getenv("ANTHROPIC_PROJECT_ID")
            )
            response = client.messages.create(
                max_tokens=1024,
                messages=[{"role": "user", "content": prompt}],
                model="claude-3-7-sonnet@20250219"
            )
            return response.content[0].text

        except APIError as e:
            if attempt < max_retries - 1:
                wait_time = 2 ** attempt  # Exponential backoff: 1s, 2s, 4s
                logger.warning(f"API error (attempt {attempt+1}/{max_retries}), "
                             f"retrying in {wait_time}s: {e}")
                time.sleep(wait_time)
            else:
                logger.error(f"API failed after {max_retries} attempts: {e}")
                raise
        except Exception as e:
            logger.error(f"Unexpected error calling LLM: {e}")
            raise
```

---

## Testing Strategy

### Current State

**No automated tests exist** - This is a known gap.

### Recommended Testing Approach

#### 1. Unit Tests for Utilities

```python
# tests/test_text_chunker.py
import pytest
from utils.text_chunker import chunk_text

def test_chunk_text_basic():
    text = "a" * 5000
    chunks = chunk_text(text, chunk_size=2000, overlap=500)
    assert len(chunks) == 3

def test_chunk_text_overlap():
    text = "0123456789" * 250  # 2500 chars
    chunks = chunk_text(text, chunk_size=2000, overlap=500)
    # Verify overlap
    assert chunks[0][-100:] == chunks[1][:100]

def test_chunk_text_short():
    text = "short"
    chunks = chunk_text(text)
    assert len(chunks) == 1
    assert chunks[0] == text
```

#### 2. Unit Tests for Vector Search

```python
# tests/test_vector_search.py
import numpy as np
from utils.vector_search import create_index, search_index

def test_create_index():
    vectors = np.random.rand(10, 768).astype(np.float32)
    index = create_index(vectors)
    assert index.ntotal == 10

def test_search_index():
    vectors = np.random.rand(100, 768).astype(np.float32)
    index = create_index(vectors)

    query = vectors[0]  # Query with first vector
    scores, indices = search_index(query, index, top_k=5)

    assert indices[0] == 0  # Should find itself first
    assert scores[0] > 0.99  # Almost perfect match
```

#### 3. Integration Tests for Nodes

```python
# tests/test_nodes.py
from flow import LoadEssaysNode, ChunkTextNode

def test_load_essays_node():
    node = LoadEssaysNode()
    shared = {
        "data_dir": "test_data/",
        "meta_csv": "test_data/meta.csv"
    }

    # Run node
    prep_res = node.prep(shared)
    exec_res = node.exec(prep_res)
    node.post(shared, prep_res, exec_res)

    # Verify
    assert "essays" in shared
    assert "metadata" in shared
    assert len(shared["essays"]) > 0

def test_chunk_text_node():
    node = ChunkTextNode()
    shared = {
        "essays": {"1": "a" * 5000},
        "metadata": pd.DataFrame([{"text_id": "1", "title": "Test"}])
    }

    prep_res = node.prep(shared)
    exec_res_list = [node.exec(item) for item in prep_res]
    node.post(shared, prep_res, exec_res_list)

    assert "chunks" in shared
    assert len(shared["chunks"]) > 1
```

#### 4. End-to-End Tests

```python
# tests/test_e2e.py
from flow import online_flow

def test_online_flow_valid_query():
    # Setup
    shared = {
        "faiss_index": load_test_index(),
        "chunk_metadata": load_test_metadata(),
        "query": "What makes a successful startup?"
    }

    # Run flow
    online_flow.run(shared)

    # Verify
    assert shared["is_valid_query"] == True
    assert "final_response" in shared
    assert "audio_file_hash" in shared

def test_online_flow_invalid_query():
    shared = {
        "faiss_index": load_test_index(),
        "chunk_metadata": load_test_metadata(),
        "query": "What's the weather today?"
    }

    online_flow.run(shared)

    assert shared["is_valid_query"] == False
    assert "only advise on startup" in shared["final_response"]
```

### Running Tests

```bash
# Install pytest
pip install pytest pytest-cov

# Run all tests
pytest tests/ -v

# Run specific test file
pytest tests/test_utils.py -v

# Run with coverage
pytest tests/ --cov=. --cov-report=html

# Run specific test
pytest tests/test_nodes.py::test_load_essays_node -v
```

---

## Deployment

### Current Deployment

**Live at:** https://pocket-pg-851564657364.us-east1.run.app/

**Platform:** Google Cloud Run (assumed)

### Local Development

```bash
# 1. Set up environment
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# 2. Configure environment variables
export ANTHROPIC_REGION=us-east5
export ANTHROPIC_PROJECT_ID=your-project-id

# 3. Generate index (first time only)
python offline_processing.py

# 4. Run application
# Option A: CLI
python main.py

# Option B: Web interface
streamlit run app.py
```

### Production Deployment (Recommended)

#### Option 1: Google Cloud Run

```bash
# 1. Create Dockerfile
cat > Dockerfile << 'EOF'
FROM python:3.9-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# Pre-generate index (if not in repo)
# RUN python offline_processing.py

EXPOSE 8501

CMD ["streamlit", "run", "app.py", "--server.port=8501", "--server.address=0.0.0.0"]
EOF

# 2. Build and push
gcloud builds submit --tag gcr.io/PROJECT_ID/ask-paul-graham

# 3. Deploy to Cloud Run
gcloud run deploy ask-paul-graham \
  --image gcr.io/PROJECT_ID/ask-paul-graham \
  --platform managed \
  --region us-east1 \
  --allow-unauthenticated \
  --set-env-vars ANTHROPIC_REGION=us-east5,ANTHROPIC_PROJECT_ID=PROJECT_ID \
  --memory 2Gi \
  --timeout 300
```

#### Option 2: Docker Compose

```yaml
# docker-compose.yml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "8501:8501"
    environment:
      - ANTHROPIC_REGION=${ANTHROPIC_REGION}
      - ANTHROPIC_PROJECT_ID=${ANTHROPIC_PROJECT_ID}
    volumes:
      - ./audio_cache:/app/audio_cache
      - ./output:/app/output
```

#### Option 3: Heroku

```bash
# 1. Create Procfile
echo "web: streamlit run app.py --server.port=$PORT" > Procfile

# 2. Deploy
heroku create ask-paul-graham
heroku config:set ANTHROPIC_REGION=us-east5
heroku config:set ANTHROPIC_PROJECT_ID=your-project-id
git push heroku main
```

### Pre-deployment Checklist

- [ ] Environment variables configured
- [ ] FAISS index pre-generated (in repo or generated on startup)
- [ ] Chunk metadata pre-generated
- [ ] Audio cache directory exists
- [ ] Dependencies pinned in requirements.txt
- [ ] Error handling added for API failures
- [ ] Logging configured appropriately
- [ ] Rate limiting implemented (if public)
- [ ] Health check endpoint added
- [ ] Monitoring/alerting set up

---

## Troubleshooting

### Common Issues

#### Issue 1: "Index file not found"

**Symptom:**
```
FileNotFoundError: [Errno 2] No such file or directory: 'output/essay_index.faiss'
```

**Solution:**
```bash
# Generate the index
python offline_processing.py

# Verify files exist
ls -lh output/
# Should see:
# - essay_index.faiss (13MB)
# - chunk_metadata.json (8.5MB)
```

#### Issue 2: "Missing environment variable"

**Symptom:**
```
KeyError: 'ANTHROPIC_PROJECT_ID'
```

**Solution:**
```bash
# Set environment variables
export ANTHROPIC_REGION=us-east5
export ANTHROPIC_PROJECT_ID=your-project-id

# OR create .env file
cat > .env << 'EOF'
ANTHROPIC_REGION=us-east5
ANTHROPIC_PROJECT_ID=your-project-id
EOF

# Load .env (if using python-dotenv)
pip install python-dotenv
# Add to code: from dotenv import load_dotenv; load_dotenv()
```

#### Issue 3: "API authentication failed"

**Symptom:**
```
anthropic.AuthenticationError: Invalid authentication credentials
```

**Solution:**
```bash
# Authenticate with gcloud
gcloud auth login
gcloud auth application-default login

# Verify project
gcloud config get-value project

# Set correct project
gcloud config set project YOUR_PROJECT_ID
```

#### Issue 4: "FAISS dimension mismatch"

**Symptom:**
```
RuntimeError: Error in faiss::IndexFlat::add: dimensions don't match (768 vs 1536)
```

**Solution:**
```python
# This happens when embedding model changed
# Solution: Regenerate index with new embeddings

# 1. Check current embedding dimension
# File: utils/embedding.py
# Verify model: text-embedding-005 → 768 dimensions

# 2. Delete old index
rm output/essay_index.faiss
rm output/chunk_metadata.json

# 3. Regenerate
python offline_processing.py
```

#### Issue 5: "Streamlit won't start"

**Symptom:**
```
ModuleNotFoundError: No module named 'streamlit'
```

**Solution:**
```bash
# Install dependencies
pip install -r requirements.txt

# Or install streamlit specifically
pip install streamlit>=1.20.0

# Verify installation
streamlit --version
```

#### Issue 6: "LLM responses are cut off"

**Symptom:**
Responses seem incomplete or truncated

**Solution:**
```python
# File: utils/call_llm.py

# Increase max_tokens
response = client.messages.create(
    max_tokens=2048,  # Increased from 1024
    messages=[{"role": "user", "content": prompt}],
    model="claude-3-7-sonnet@20250219"
)
```

#### Issue 7: "Audio files not playing"

**Symptom:**
Audio player shows but no sound

**Solution:**
```bash
# 1. Check audio file exists
ls -lh audio_cache/

# 2. Verify file format
file audio_cache/*.wav
# Should show: WAVE audio

# 3. Test file locally
# On Mac: afplay audio_cache/HASH.wav
# On Linux: aplay audio_cache/HASH.wav

# 4. Check browser console for errors
# F12 → Console tab
```

#### Issue 8: "Query processing is slow"

**Symptom:**
Queries take >30 seconds to process

**Solution:**
```python
# Profile the bottlenecks

import time

# Add timing logs
start = time.time()
# ... operation ...
logger.info(f"Operation took {time.time() - start:.2f}s")

# Common bottlenecks:
# 1. LLM calls (5-10s each)
# 2. TTS generation (2-4s)

# Optimizations:
# - Reduce chunk count (5 → 3)
# - Use faster model (Haiku instead of Sonnet)
# - Parallelize LLM calls (if possible)
# - Cache more aggressively
```

### Debugging Tips

#### Enable Debug Logging

```python
# File: flow.py or app.py

# Change logging level
logging.basicConfig(
    level=logging.DEBUG,  # Changed from INFO
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)

# Now you'll see all DEBUG logs
```

#### Inspect Shared Store

```python
# Add at any point in flow
import json

def debug_node(Node):
    def post(self, shared, prep_res, exec_res):
        # Print shared store
        print(json.dumps({k: str(v)[:100] for k, v in shared.items()}, indent=2))
        shared["result"] = exec_res
        return "default"
```

#### Test Individual Nodes

```python
# Test a single node in isolation
from flow import VerifyQueryNode

node = VerifyQueryNode()

shared = {
    "query": "What makes a good startup idea?"
}

prep_res = node.prep(shared)
exec_res = node.exec(prep_res)
routing = node.post(shared, prep_res, exec_res)

print(f"Valid: {shared['is_valid_query']}")
print(f"Routing: {routing}")
```

#### Check API Quotas

```bash
# Check Vertex AI quotas
gcloud compute project-info describe --project=PROJECT_ID

# View API usage
gcloud logging read "resource.type=aiplatform.googleapis.com" --limit 50
```

---

## Best Practices Summary

### Do's ✅

1. **Follow PocketFlow Patterns**
   - Separate I/O (prep/post) from logic (exec)
   - Use BatchNode for parallel processing
   - Keep nodes focused and single-purpose

2. **Add Comprehensive Logging**
   - Log at INFO level for important events
   - Log at DEBUG level for detailed tracing
   - Include context (IDs, counts, previews)

3. **Handle Errors Gracefully**
   - Add try/except blocks for API calls
   - Implement retry logic with exponential backoff
   - Provide user-friendly error messages

4. **Document Your Changes**
   - Update docstrings
   - Add comments for complex logic
   - Update design.md if architecture changes

5. **Test Before Deploying**
   - Test CLI: `python main.py`
   - Test web: `streamlit run app.py`
   - Test with various queries
   - Verify audio generation

6. **Use Type Hints**
   ```python
   def process(input: str, count: int) -> List[Dict]:
   ```

7. **Cache Appropriately**
   - Use LRU cache for expensive computations
   - Use file cache for generated assets
   - Load resources once at startup

8. **Validate Structured Outputs**
   ```python
   assert "field" in result
   assert isinstance(result["field"], expected_type)
   ```

### Don'ts ❌

1. **Don't Access Shared Store in exec()**
   - exec() should be stateless
   - Use prep() to extract inputs
   - Use post() to store outputs

2. **Don't Hard-code Configuration**
   - Use environment variables
   - Use config files
   - Make values tunable

3. **Don't Ignore Errors**
   - Don't use bare except clauses
   - Don't silently swallow exceptions
   - Don't fail without logging

4. **Don't Mutate Inputs**
   - Create new objects instead
   - Avoid side effects
   - Keep functions pure

5. **Don't Skip Documentation**
   - Don't commit without docstrings
   - Don't leave TODOs unresolved
   - Don't assume code is self-documenting

6. **Don't Over-engineer**
   - Keep it simple
   - Follow existing patterns
   - Don't add unnecessary abstraction

7. **Don't Commit Secrets**
   - Use .env files (gitignored)
   - Use environment variables
   - Never commit API keys

8. **Don't Break Backward Compatibility**
   - Maintain existing data structures
   - Version your changes
   - Test with existing data

---

## Quick Reference

### Key File Locations

```
flow.py:27-142      # Offline processing nodes
flow.py:145-424     # Online processing nodes
flow.py:427-458     # Flow definitions
utils/call_llm.py   # LLM wrapper
utils/vector_search.py  # FAISS operations
app.py:58-86        # System initialization
app.py:192-248      # Query processing logic
```

### Key Environment Variables

```bash
ANTHROPIC_REGION        # Google Cloud region (default: us-east5)
ANTHROPIC_PROJECT_ID    # Google Cloud project ID (required)
```

### Key Commands

```bash
# Generate index
python offline_processing.py

# Run CLI
python main.py

# Run web interface
streamlit run app.py

# Run tests (when implemented)
pytest tests/ -v
```

### Key Configuration Values

```python
# Chunking
chunk_size = 2000      # Characters per chunk
overlap = 500          # Character overlap

# Vector search
top_k = 5              # Number of chunks to retrieve

# LLM
model = "claude-3-7-sonnet@20250219"
max_tokens = 1024

# Cache
lru_cache_size = 1000  # LLM call cache
```

### Key Data Structures

```python
# Chunk structure
{
    "id": "essay_id_chunk_n",
    "text": "chunk content",
    "essay_id": "essay_id",
    "position": n,
    "title": "Essay Title",
    "date": "date"
}

# Retrieved chunk structure
{
    "text": "chunk text",
    "metadata": {...},
    "score": float,
    "is_relevant": bool,
    "relevance_explanation": str
}

# Final response structure
{
    "content": str,
    "metadata": {"source_count": int}
}
```

---

## Conclusion

This guide covers the essential information AI assistants need to work effectively with this codebase. Key takeaways:

1. **Architecture**: RAG pattern with two-phase processing (offline/online)
2. **Framework**: PocketFlow with Node/BatchNode patterns
3. **Data Flow**: Shared store pattern for inter-node communication
4. **Conventions**: Clear separation of I/O and logic, comprehensive logging
5. **Common Tasks**: Well-documented patterns for typical modifications

**Remember:**
- Keep changes simple and aligned with existing patterns
- Test thoroughly before committing
- Document all modifications
- Follow PocketFlow best practices
- Add error handling and logging

**Resources:**
- README.md - Project overview
- docs/design.md - Detailed design document
- UPDATES.md - Current status and issues
- .cursorrules - Detailed AI assistant guidelines (63KB)

For questions or clarifications, refer to the design document or examine existing code for patterns.

---

**Document Maintained By:** AI Assistant Team
**Last Updated:** November 17, 2025
**Version:** 1.0
