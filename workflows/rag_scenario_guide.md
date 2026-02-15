# RAG Scenario Guide: Choosing the Right Workflow

This guide helps you choose the optimal RAG component—Corrective RAG (CRAG), Self-Reflective RAG, or Hybrid Search—based on your specific use case and data characteristics.

## Quick Lookup Table

| Scenario                           | Recommended Workflow         | Why?                                                                              |
| :--------------------------------- | :--------------------------- | :-------------------------------------------------------------------------------- |
| **High Precision / Fact-Checking** | **Self-Reflective RAG**      | Ensures answers are strictly grounded in retrieved docs; hallucinates less.       |
| **Ambiguous / Current Events**     | **Corrective RAG (CRAG)**    | Dynamically pulls in web data when internal docs are insufficient or outdated.    |
| **Specific Terminology / IDs**     | **Hybrid Search (Sparse)**   | Keyword matching (BM25) finds exact matches that semantic search might miss.      |
| **Complex Research**               | **Both (CRAG + Reflective)** | Maximizes accuracy by combining external search with rigorous self-verification.  |
| **General Q&A**                    | **Hybrid Search**            | Best baseline performance balancing semantic understanding and keyword precision. |

---

## 1. Scenario: The "Fact-Checker" (High Accuracy)
**Use Case:** Legal contracts, medical guidelines, technical manual verification.
**Challenge:** LLMs often "hallucinate" plausible-sounding but incorrect details.
**Solution: Self-Reflective RAG**

### Workflow
1. **Retrieve:** Fetch documents from the vector store.
2. **Generate:** Draft an initial answer.
3. **Reflect:** The LLM acts as a critic. It checks: *Is every claim in this answer supported by a citation?*
4. **Loop:** If unsupported claims are found, it rewrites the query and tries again.

**Configuration:**
```bash
# .env
MODE=self_reflective
REFLECTION_MIN_SCORE=0.8
```

---

## 2. Scenario: The "Researcher" (Handling Unknowns)
**Use Case:** Market research, news analysis, customer support for new issues.
**Challenge:** The internal knowledge base might be incomplete or outdated.
**Solution: Corrective RAG (CRAG)**

### Workflow
1. **Retrieve:** distinct from current docs.
2. **Evaluate:** An LLM "grader" assesses relevance.
   - *Score < 0.5 (Ambiguous/Irrelevant)?* -> **Trigger Web Search**.
3. **Augment:** Combine internal docs with fresh web results to answer.

**Configuration:**
```bash
# .env
MODE=crag
CRAG_AMBIGUOUS_THRESHOLD=0.5
TAVILY_API_KEY=sk-...
```

---

## 3. Scenario: The "Technician" (finding Part Numbers/Codes)
**Use Case:** Searching for SKU `XJ-900-V2`, Error Code `0x80040154`, or specific function names.
**Challenge:** Semantic search (embeddings) struggles with exact matches of arbitrary strings or acronyms.
**Solution: Hybrid Search (Feature: Sparse Vectors)**

### Workflow
1. **Sparse Vector:** Tokenizes query into keywords (e.g., `["error", "0x80040154"]`).
2. **Dense Vector:** Captures meaning (e.g., "system failure").
3. **Fusion (RRF):** Ranks documents higher if they contain the **exact** error code, even if the semantic score is lower.

**Configuration:**
```bash
# .env
HYBRID_SEARCH_ENABLED=true
SPARSE_VECTOR_ENABLED=true
```

---

## 4. Scenario: The "Deep Dive" (Maximum Completeness)
**Use Case:** Generating a comprehensive report where you cannot afford to miss anything.
**Challenge:** You need the breath of the web AND the strict accuracy of verified citations.
**Solution: "Both" Mode (CRAG + Self-Reflective)**

### Workflow
1.  **Retrieve** internal docs.
2.  **CRAG Evaluation:** If internal docs are weak, **Web Search** adds context.
3.  **Generate** answer using (Docs + Web).
4.  **Self-Correction:** Verify the generated answer against the combined context.
5.  **Refine:** If the answer is still weak, loop back.

**Warning:** This mode has the highest latency (15-45s) but produces the highest quality output.

**Configuration:**
```bash
# .env
MODE=both
```

---

## Summary Decision Diagram

```mermaid
flowchart TD
    Start([User Query]) --> TermsCheck{"Contains<br/>Specific Codes/IDs?"}
    
    TermsCheck -->|Yes| Hybrid["Use Hybrid Search<br/>(BM25 + Vectors)"]
    TermsCheck -->|No| Semantic["Use Dense/Hybrid"]
    
    Hybrid --> CtxCheck{"Internal Data<br/>Sufficient?"}
    Semantic --> CtxCheck
    
    CtxCheck -->|No / Unknown| CRAG["Use CRAG Mode<br/>(Web Search Fallback)"]
    CtxCheck -->|Yes| AccCheck{"Requires<br/>Strict Citations?"}
    
    AccCheck -->|Yes| SelfRef["Use Self-Reflective Mode"]
    AccCheck -->|No| Standard["Standard RAG"]
    
    CRAG --> CombCheck{"Need Max<br/>Reliability?"}
    CombCheck -->|Yes| BothMode["Use 'Both' Mode<br/>(CRAG + Reflection)"]
    CombCheck -->|No| Result([Return Answer])
    
    SelfRef --> Result
    Standard --> Result
    
    style BothMode fill:#f9f,stroke:#333,stroke-width:2px
    style CRAG fill:#bbf,stroke:#333,stroke-width:2px
    style SelfRef fill:#bfb,stroke:#333,stroke-width:2px
    style Hybrid fill:#fbb,stroke:#333,stroke-width:2px
```
