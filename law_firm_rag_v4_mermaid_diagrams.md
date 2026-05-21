# Law Firm RAG System Design v4 — Complete Mermaid.js Diagrams

> All diagrams below are self-contained and renderable in any Mermaid-compatible viewer (GitHub, Notion, VS Code preview, mermaid.live, etc.)

---

## 1. Master Architecture Overview

```mermaid
flowchart TB
    subgraph USER["👤 LAWYER-FACING UI (Layer 13)"]
        Q["User Query"]
        UI["Response + Sources + Warnings"]
        FB["Feedback (👍/👎)"]
    end

    subgraph SEC["🔐 SECURITY PERIMETER"]
        direction TB
        L0["Layer 0: Matter-Level Security\n• OAuth 2.0 / SAML SSO\n• JWT (15-min TTL)\n• Triple RLS Enforcement\n• Rate Limiting\n• Data Residency"]
        L05["Layer 0.5: Adversarial Query Defense\n• Intent Classification\n• Jailbreak Detection\n• Query Sanitization"]
        L0 --> L05
    end

    subgraph OFFLINE["📥 OFFLINE PIPELINE"]
        direction TB
        L1["Layer 1: Ingestion Pipeline\n• OCR (pdfplumber / Textract / LayoutLM)\n• Legal Document Parser\n• Data Poisoning Detection\n• Human Attestation Workflow\n• PII/PHI Detection\n• Document Versioning\n• Dedup & Delta Indexing"]
        L2["Layer 2: Legal-Aware Chunking\n• 3 Granularities (128/512/2048 tok)\n• Defined Terms Linking\n• Table/Schedule Extraction\n• Citation Graph Linking\n• Context Prepend Strategy"]
        L3["Layer 3: Knowledge Graph\n• Neo4j Citation Graph\n• Jurisdiction Hierarchy Engine\n• Preemption Analysis (3 types)\n• Circuit Split Detection\n• Westlaw KeyCite Integration"]
        L4["Layer 4: Embedding & Hybrid Index\n• BGE-large Fine-tuned (1024-dim)\n• Weaviate/Qdrant (HNSW)\n• Elasticsearch (BM25)\n• Redis Semantic Cache\n• Document Freshness Scoring"]
        L1 --> L2 --> L3 --> L4
    end

    subgraph ONLINE["🔍 ONLINE QUERY PATH"]
        direction TB
        L5["Layer 5: Retrieval\n• Query Classification (Fast/Deep)\n• HyDE Expansion\n• Dense + BM25 + Graph Retrieval\n• RRF Fusion\n• Cross-Encoder Reranker\n• Sufficiency Pre-Check"]
        L6["Layer 6: Conflict & Verification\n• NLI Conflict Scorer\n• Temporal Conflict Resolution\n• Jurisdictional Conflict Resolution\n• Good-Law Check (Westlaw KeyCite)\n• Circuit Split Detection"]
        L7["Layer 7: Guard Stack\n• 6 Core Guards (always-on)\n• 3 Conditional Guards (risk-based)\n• Circuit Breaker Pattern\n• Fail-Closed on ALL guards"]
        L8["Layer 8: Generation\n• Stage 1: Extractive (verbatim quotes)\n• Extract Verification (Guard 3)\n• Stage 2: Abstractive (synthesis)\n• Constrained Decoding\n• PII Redaction"]
        L5 --> L6 --> L7 --> L8
    end

    subgraph PLATFORM["⚙️ PLATFORM LAYERS"]
        direction TB
        L9["Layer 9: Observability\n• 10K-Example Eval Suite\n• Corpus Gap Detector\n• Canary/Shadow Deployment\n• A/B Testing Framework\n• Embedding Drift Detection\n• Lawyer Feedback Loop"]
        L10["Layer 10: Disaster Recovery\n• Multi-AZ Deployment\n• Graceful Degradation Matrix\n• WORM Audit Storage (S3 Object Lock)\n• Chaos Engineering Drills"]
        L11["Layer 11: Validation\n• 90-Day Pilot Protocol\n• Red Team Exercises\n• External Security Audit"]
        L12["Layer 12: Operations\n• 12-Person Team\n• 18-Month Phased Build\n• $2.0M/yr TCO"]
    end

    Q --> L0
    L05 -->|"Authenticated\n& Sanitized\nQuery"| L5
    L8 -->|"Verified\nResponse"| UI
    UI --> FB
    FB -->|"Weekly\nReview"| L9
    L9 -.->|"Metrics &\nAlerts"| L10
    L4 -.->|"Indexed\nCorpus"| L5
    L3 -.->|"Graph\nQueries"| L6

    style SEC fill:#1a1a2e,stroke:#e94560,color:#fff
    style OFFLINE fill:#16213e,stroke:#0f3460,color:#fff
    style ONLINE fill:#0f3460,stroke:#533483,color:#fff
    style PLATFORM fill:#1a1a2e,stroke:#533483,color:#fff
    style USER fill:#533483,stroke:#e94560,color:#fff
```

---

## 2. Security Perimeter — Triple RLS Enforcement

```mermaid
flowchart TB
    subgraph AUTH["Authentication"]
        IDP["Firm IdP\n(Okta / Azure AD)"]
        JWT["Signed JWT\n(15-min TTL)"]
        SA["Service Accounts\n(IP Allowlist)"]
    end

    subgraph LAYER1_SEC["RLS Layer 1: API Gateway"]
        GW["API Gateway"]
        MMS["Matter Management\nSystem"]
        GW -->|"Validate\nmatter_ids[]"| MMS
        MMS -->|"Authorized\nmatter_ids[]"| GW
    end

    subgraph LAYER2_SEC["RLS Layer 2: Vector DB Query"]
        VDB_FILTER["Mandatory Predicate:\nmatter_id IN allowed_list\nAND status = active\nAND effective_date <= query_date"]
    end

    subgraph LAYER3_SEC["RLS Layer 3: Response Auditor"]
        AUDIT["Post-Retrieval Audit:\nEvery chunk.matter_id\n∈ user.matter_ids?"]
        BLOCK["🚫 SECURITY INCIDENT\nResponse Blocked\nIncident Logged\nAlert Triggered"]
        PASS["✅ Response Released\nto User"]
    end

    subgraph RATE["Rate Limiting & Abuse Detection"]
        RL["Per-User Limits:\n100 queries/hr\n500 queries/day\n10 queries/min burst"]
        AD["Anomaly Detection:\n• >5 matters in 1hr\n• Exfiltration patterns\n• New IP + new device"]
    end

    subgraph PRIV["Privilege Tiers"]
        T0["Tier 0: Published Law\n(All firm users)"]
        T1["Tier 1: Internal Memos\n(Matter team only)"]
        T2["Tier 2: Work Product\n(Named attorneys)"]
        T3["Tier 3: Privileged Comms\n(Explicit per-user grant)"]
    end

    IDP -->|"OAuth 2.0\nSAML SSO"| JWT
    JWT --> GW
    SA --> GW
    GW -->|"✅ Authorized"| VDB_FILTER
    GW -->|"❌ Unauthorized"| BLOCK
    VDB_FILTER --> AUDIT
    AUDIT -->|"Mismatch"| BLOCK
    AUDIT -->|"All Clear"| PASS
    RL --> GW
    AD --> GW

    style BLOCK fill:#e94560,stroke:#e94560,color:#fff
    style PASS fill:#2ecc71,stroke:#27ae60,color:#fff
    style AUTH fill:#1a1a2e,stroke:#e94560,color:#fff
    style LAYER1_SEC fill:#16213e,stroke:#0f3460,color:#fff
    style LAYER2_SEC fill:#0f3460,stroke:#533483,color:#fff
    style LAYER3_SEC fill:#1a1a2e,stroke:#533483,color:#fff
```

---

## 3. Ingestion Pipeline — Data Integrity Flow

```mermaid
flowchart TB
    DOC["📄 New Document\nUploaded"]

    subgraph EXTRACT["Extraction"]
        TYPE{"Document\nType?"}
        PDF["Native PDF\n(pdfplumber)"]
        SCAN["Scanned Doc\n(Tesseract + Textract)"]
        LAYOUT["Complex Layout\n(LayoutLM)"]
    end

    subgraph QUALITY["Quality Gate"]
        OCR_CHECK{"OCR\nConfidence\n≥ 85%?"}
        HUMAN_Q["👤 Human Review\nQueue"]
        PROCEED["Proceed with\nConfidence Score"]
    end

    subgraph INTEGRITY["Data Integrity Verification"]
        DOCTYPE{"Doc Type?"}
        
        PUB["Published Law / Case Law"]
        INT["Internal (Contract / Memo)"]
        
        WESTLAW["Cross-Reference:\nWestlaw / PACER /\nGov Gazette API"]
        ATTEST["Human Attestation\nWorkflow"]
        
        VERIFY{"Verified?"}
        QUARANTINE["🔴 QUARANTINE\nDo Not Index\nAlert Security"]
        UNVERIFIED["⚠️ Flag: Unverified\nLower Confidence Weight"]
        ATTESTED["✅ Attested\nIndex with Provenance"]
    end

    subgraph SCAN_SEC["Security Scanning"]
        INJECTION["Prompt Injection\nScanner"]
        PII["PII/PHI\nDetector"]
        POISON["AI-Generated\nFake Detector\n(Perplexity Check)"]
    end

    subgraph INDEX["Indexing"]
        DEDUP["MinHash LSH\nDeduplication"]
        DELTA["Delta Indexing\n(SHA-256 per section)"]
        CHUNK["Legal-Aware\nChunking\n(Layer 2)"]
        EMBED["Embedding\n(Layer 4)"]
        GRAPH["Knowledge Graph\nIngestion (Layer 3)"]
        META["Metadata Store\n(PostgreSQL)"]
    end

    DOC --> TYPE
    TYPE -->|"Native"| PDF
    TYPE -->|"Scanned"| SCAN
    TYPE -->|"Complex"| LAYOUT
    
    PDF --> OCR_CHECK
    SCAN --> OCR_CHECK
    LAYOUT --> OCR_CHECK
    
    OCR_CHECK -->|"No"| HUMAN_Q
    OCR_CHECK -->|"Yes"| PROCEED
    HUMAN_Q -->|"After Review"| PROCEED
    
    PROCEED --> DOCTYPE
    DOCTYPE -->|"Public"| PUB
    DOCTYPE -->|"Internal"| INT
    
    PUB --> WESTLAW
    INT --> ATTEST
    
    WESTLAW --> VERIFY
    VERIFY -->|"Match"| INJECTION
    VERIFY -->|"Mismatch"| QUARANTINE
    VERIFY -->|"API Down"| UNVERIFIED
    UNVERIFIED --> INJECTION
    
    ATTEST -->|"Attested"| ATTESTED
    ATTESTED --> INJECTION
    ATTEST -->|"7 days\nno response"| HUMAN_Q
    
    INJECTION -->|"Clean"| PII
    INJECTION -->|"Detected"| QUARANTINE
    PII --> POISON
    POISON -->|"Clean"| DEDUP
    POISON -->|"Suspicious"| HUMAN_Q
    
    DEDUP -->|"New Doc"| CHUNK
    DEDUP -->|"Update"| DELTA
    DELTA --> CHUNK
    CHUNK --> EMBED
    CHUNK --> GRAPH
    CHUNK --> META

    style QUARANTINE fill:#e94560,stroke:#c0392b,color:#fff
    style ATTESTED fill:#2ecc71,stroke:#27ae60,color:#fff
    style HUMAN_Q fill:#f39c12,stroke:#e67e22,color:#fff
    style UNVERIFIED fill:#f39c12,stroke:#e67e22,color:#fff
```

---

## 4. Knowledge Graph Schema — Jurisdiction Hierarchy

```mermaid
graph TB
    subgraph NODES["Node Types"]
        CASE["🏛️ Case"]
        STATUTE["📜 Statute"]
        CONTRACT["📋 Contract"]
        CLAUSE["§ Clause"]
        PARTY["👤 Party"]
        JURIS["🌐 Jurisdiction"]
        ISSUE["⚖️ Legal Issue"]
    end

    subgraph EDGES["Edge Types"]
        direction LR
        E1["CITES / CITED_BY"]
        E2["OVERTURNS"]
        E3["DISTINGUISHES"]
        E4["AMENDS / SUPERSEDES"]
        E5["PARTY_TO"]
        E6["GOVERNED_BY"]
        E7["ADDRESSES"]
        E8["BINDS"]
    end

    subgraph HIERARCHY["Jurisdiction Hierarchy"]
        SCOTUS["US Supreme Court\n(Binds: National)"]
        
        CA1["1st Circuit"]
        CA2["2nd Circuit"]
        CA9["9th Circuit"]
        CA_MORE["... 13 Circuits"]
        
        SDNY["SDNY"]
        CDCA["C.D. Cal"]
        DIST_MORE["... Districts"]
        
        STATE_SUP["State Supreme\nCourt"]
        STATE_APP["State Appellate\nCourt"]
        STATE_TRIAL["State Trial\nCourt"]
        
        SCOTUS -->|"BINDS"| CA1
        SCOTUS -->|"BINDS"| CA2
        SCOTUS -->|"BINDS"| CA9
        SCOTUS -->|"BINDS"| CA_MORE
        CA2 -->|"BINDS"| SDNY
        CA9 -->|"BINDS"| CDCA
        CA9 -->|"BINDS"| DIST_MORE
        
        STATE_SUP -->|"BINDS"| STATE_APP
        STATE_APP -->|"BINDS"| STATE_TRIAL
    end

    subgraph PREEMPTION["Federal Preemption Analysis"]
        FED_LAW["Federal Statute"]
        STATE_LAW["State Statute"]
        
        EXPRESS["Express Preemption\n(Explicit preemption clause)"]
        FIELD["Field Preemption\n(Pervasive federal regulation)"]
        CONFLICT["Conflict Preemption\n(Impossible to comply with both)"]
        SAVINGS["Savings Clause\n(State remedies preserved)"]
        
        FED_LAW --> EXPRESS
        FED_LAW --> FIELD
        FED_LAW --> CONFLICT
        FED_LAW --> SAVINGS
        
        EXPRESS -->|"State law\npreempted"| STATE_LAW
        FIELD -->|"State law\npreempted"| STATE_LAW
        CONFLICT -->|"Federal\ncontrols"| STATE_LAW
        SAVINGS -->|"State law\nsurvives"| STATE_LAW
    end

    subgraph SPLIT["Circuit Split Detection"]
        ISSUE_X["Legal Issue X"]
        FOR["Circuits FOR:\n5th, 11th"]
        AGAINST["Circuits AGAINST:\n9th, 2nd"]
        SCOTUS_STATUS["SCOTUS Status:\nNot Yet Resolved"]
        
        ISSUE_X --> FOR
        ISSUE_X --> AGAINST
        ISSUE_X --> SCOTUS_STATUS
    end

    style SCOTUS fill:#e94560,stroke:#c0392b,color:#fff
    style SAVINGS fill:#2ecc71,stroke:#27ae60,color:#fff
    style EXPRESS fill:#e94560,stroke:#c0392b,color:#fff
    style FIELD fill:#e94560,stroke:#c0392b,color:#fff
    style CONFLICT fill:#f39c12,stroke:#e67e22,color:#fff
```

---

## 5. Online Query Path — Full Flow

```mermaid
flowchart TB
    QUERY["🔍 User Query"]

    subgraph CACHE_CHECK["Cache Layer"]
        REDIS{"Redis Cache\nSHA-256(query +\nmatter_id +\nas_of_date)"}
        HIT["✅ Cache Hit\n< 100ms"]
    end

    subgraph CLASSIFY["Query Classification"]
        INTENT{"Query Intent\nClassifier"}
        ADV["🚫 BLOCKED\nAdversarial"]
        OOS["ℹ️ Out of Scope\nPolite Refusal"]
        SIMPLE["⚡ Fast Path\n(Simple Lookup)"]
        DEEP["🔬 Deep Path\n(Multi-Hop)"]
    end

    subgraph EXPAND["Query Expansion"]
        HYDE["HyDE: Generate\nHypothetical Answer"]
        SYNONYMS["Legal Synonym\nExpansion"]
        CITE_NORM["Citation\nNormalization"]
    end

    subgraph RETRIEVE["Hybrid Retrieval"]
        DENSE["Dense Vector\nSearch\n(Bi-Encoder)\nTop-100"]
        BM25["BM25 Sparse\nSearch\n(Elasticsearch)\nTop-100"]
        GRAPH_R["Graph\nTraversal\n(Neo4j)\nDepth ≤ 2"]
        RRF["RRF Fusion\nscore = Σ 1/(k+rank)\nk=60"]
        FRESH["Freshness\nScoring\n(Decay by doc_type)"]
    end

    subgraph RERANK["Reranking"]
        CE["Cross-Encoder\nReranker\n(BGE-reranker-large)"]
        THRESH{"Score\n≥ 0.3?"}
        SUFF{"Retrieval\nSufficiency\n≥ 0.7?"}
        INSUFF["⬛ ABSTAIN\nInsufficient Evidence"]
    end

    subgraph CONFLICT_CHECK["Conflict & Verification"]
        NLI_CONF["NLI Conflict\nScorer\n(DeBERTa-v3)"]
        GOOD_LAW["Good-Law Check\n(Westlaw KeyCite)"]
        JURIS_VAL["Jurisdiction\nValidation"]
        SPLIT_DET["Circuit Split\nDetection"]
    end

    QUERY --> REDIS
    REDIS -->|"Hit"| HIT
    HIT --> RESPONSE
    REDIS -->|"Miss"| INTENT

    INTENT -->|"Adversarial"| ADV
    INTENT -->|"Out of Scope"| OOS
    INTENT -->|"Simple"| SIMPLE
    INTENT -->|"Complex"| DEEP

    SIMPLE --> EXPAND
    DEEP -->|"Decompose into\nsub-queries\n(max 4 hops)"| EXPAND

    EXPAND --> DENSE
    EXPAND --> BM25
    EXPAND --> GRAPH_R
    
    HYDE --> DENSE
    SYNONYMS --> BM25
    CITE_NORM --> BM25

    DENSE --> RRF
    BM25 --> RRF
    GRAPH_R --> RRF
    RRF --> FRESH
    FRESH --> CE
    
    CE --> THRESH
    THRESH -->|"< 3 chunks\npass"| INSUFF
    THRESH -->|"≥ 3 chunks"| SUFF
    SUFF -->|"< 0.4"| INSUFF
    SUFF -->|"≥ 0.4"| NLI_CONF

    NLI_CONF --> GOOD_LAW
    GOOD_LAW --> JURIS_VAL
    JURIS_VAL --> SPLIT_DET
    SPLIT_DET --> GEN["Layer 8:\nGeneration"]
    GEN --> RESPONSE["📤 Response\nto User"]

    style ADV fill:#e94560,stroke:#c0392b,color:#fff
    style INSUFF fill:#636e72,stroke:#2d3436,color:#fff
    style HIT fill:#2ecc71,stroke:#27ae60,color:#fff
    style RESPONSE fill:#2ecc71,stroke:#27ae60,color:#fff
```

---

## 6. Anti-Hallucination Guard Stack — 6 Core + 3 Conditional

```mermaid
flowchart TB
    INPUT["Retrieval Output\n(Top-10 Verified Chunks)"]

    subgraph RISK["Risk Classification"]
        RISK_CLASS{"Query Risk\nLevel?"}
        LOW["LOW RISK\n• Simple lookup\n• High reranker score\n• Single source"]
        MED["MEDIUM RISK\n• Multi-source\n• Moderate ambiguity\n• Contracts"]
        HIGH["HIGH RISK\n• Multi-hop\n• Case law\n• Conflicts detected\n• Low sufficiency"]
    end

    subgraph CORE["🟢 CORE GUARDS (Always-On)"]
        direction TB
        G1["Guard 1: Citation-Grounded\nSystem Prompt\n(Preventive)\n~0ms"]
        G2["Guard 2: Constrained\nStructured Output\n(API-level + Pydantic)\n~5ms"]
        G3["Guard 3: Extract\nVerification\n(String match between stages)\n~20ms"]
        G4["Guard 4: Citation\nVerifier\n(Programmatic: exists? + match? + auth?)\n~30ms"]
        G5["Guard 5: Faithfulness\nScorer\n(DeBERTa NLI, threshold 0.72)\n~150ms"]
        G6["Guard 6: Confident\nAbstention\n(Fallback — last line of defense)\n~10ms"]
    end

    subgraph CONDITIONAL["🟡 CONDITIONAL GUARDS (Risk-Based)"]
        direction TB
        G7["Guard 7: Prompt Injection\nFirewall\n(If external/unattested sources)\n~20ms"]
        G8["Guard 8: Reasoning Chain\nValidator\n(Syllogism + Rules Engine)\n~50ms"]
        G9["Guard 9: Multi-Model\nConsensus\n(Model B parallel + extract trace)\n~0ms added*"]
    end

    subgraph DECISIONS["Outcomes"]
        PASS_ALL["✅ ALL GUARDS PASS\nResponse Released"]
        FAIL_ONE["🚫 ANY GUARD FAILS\nResponse Blocked"]
        REGEN["🔄 Regenerate Once\n(If faithfulness borderline)"]
        ABSTAIN["⬛ ABSTAIN\n(Insufficient evidence)"]
    end

    subgraph CIRCUIT["Circuit Breaker (Every Guard)"]
        CB_CLOSED["CLOSED\n(Healthy: guard runs)"]
        CB_OPEN["OPEN\n(Unhealthy: auto-BLOCK)"]
        CB_HALF["HALF-OPEN\n(Testing recovery)"]
        
        CB_CLOSED -->|"3 consecutive\nfailures"| CB_OPEN
        CB_OPEN -->|"60s test"| CB_HALF
        CB_HALF -->|"Test passes"| CB_CLOSED
        CB_HALF -->|"Test fails"| CB_OPEN
    end

    INPUT --> RISK_CLASS
    RISK_CLASS --> LOW
    RISK_CLASS --> MED
    RISK_CLASS --> HIGH

    LOW -->|"Core only"| G1
    MED -->|"Core + G7"| G1
    HIGH -->|"Core + G7,G8,G9"| G1

    G1 --> G2 --> G3 --> G4 --> G5 --> G6

    G6 -->|"LOW risk"| PASS_ALL
    G6 -->|"MED risk"| G7
    G6 -->|"HIGH risk"| G7
    G7 --> G8
    G8 --> G9
    G9 --> PASS_ALL

    G2 -->|"Schema\nviolation"| FAIL_ONE
    G3 -->|">50% extracts\nfabricated"| ABSTAIN
    G4 -->|">1 citation\nfailed"| FAIL_ONE
    G5 -->|">2 claims\nunfaithful"| REGEN
    G5 -->|"Security\nmismatch"| FAIL_ONE
    G6 -->|"Trigger\nconditions met"| ABSTAIN
    G7 -->|"Injection\ndetected"| FAIL_ONE
    G9 -->|"Correlated\nhallucination"| FAIL_ONE

    REGEN -->|"2nd failure"| ABSTAIN

    style PASS_ALL fill:#2ecc71,stroke:#27ae60,color:#fff
    style FAIL_ONE fill:#e94560,stroke:#c0392b,color:#fff
    style ABSTAIN fill:#636e72,stroke:#2d3436,color:#fff
    style REGEN fill:#f39c12,stroke:#e67e22,color:#fff
    style CB_OPEN fill:#e94560,stroke:#c0392b,color:#fff
    style CB_CLOSED fill:#2ecc71,stroke:#27ae60,color:#fff
    style CB_HALF fill:#f39c12,stroke:#e67e22,color:#fff
```

---

## 7. Extractive-then-Abstractive Generation Flow

```mermaid
flowchart TB
    subgraph INPUT_STAGE["Input Assembly"]
        CHUNKS["Top-10 Verified Chunks\n(from Layer 5+6)"]
        CONFLICTS["Conflict Notices\n(from Layer 6)"]
        WARNINGS["Good-Law Warnings\n(from Layer 6)"]
        JURIS_TAGS["Jurisdiction Tags\n(binding / persuasive)"]
    end

    subgraph STAGE1["STAGE 1 — Extractive Pass"]
        S1_PROMPT["System Prompt:\nExtract ONLY verbatim quotes\nfrom provided documents.\nDo NOT paraphrase or add text."]
        S1_CTX["Context: Full chunks\nwith metadata headers"]
        S1_LLM["LLM Model A\n(Primary)\ntemperature=0"]
        S1_OUT["Output: List of\nexact quotes +\nchunk_id + relevance"]
    end

    subgraph VERIFY["GUARD 3 — Extract Verification"]
        MATCH{"For each quote:\nExact string match\nin cited chunk?"}
        EXACT["✅ Exact Match\n→ VERIFIED"]
        FUZZY{"Levenshtein ≤ 5\nAND Jaccard > 0.95?"}
        FUZZY_PASS["⚠️ Minor Paraphrase\n→ VERIFIED with flag"]
        FABRICATED["🚫 FABRICATED\n→ REMOVED"]
        
        COUNT{">50% quotes\nremoved?"}
        ABORT["⬛ ABORT\nAbstain — LLM is\nfabricating sources"]
        CONTINUE["Proceed with\nverified extracts only"]
    end

    subgraph STAGE2["STAGE 2 — Abstractive Pass"]
        S2_PROMPT["System Prompt:\nSynthesize answer using\nONLY the verified extracts below.\nCite by extract number."]
        S2_INPUT["Input: VERIFIED quotes only\n(not full chunks)"]
        
        S2_LLM_A["LLM Model A\n(Primary)\ntemperature=0"]
        S2_LLM_B["LLM Model B\n(Consensus)\ntemperature=0"]
        
        S2_OUT_A["Output A:\nJSON response"]
        S2_OUT_B["Output B:\nJSON response"]
    end

    subgraph CONSENSUS["GUARD 9 — Multi-Model Consensus"]
        COMPARE["Compare claims\nfrom A and B"]
        AGREED{"Claim in\nboth outputs?\n(sim > 0.85)"}
        TRACE{"Claim traces to\nverified extract?"}
        INCLUDE["✅ INCLUDE\nin final response"]
        CORR_HALL["🚫 CORRELATED\nHALLUCINATION\nBoth models agree\nbut no source → STRIP"]
        DISPUTED["⚠️ DISPUTED\nOnly in one model → STRIP"]
    end

    subgraph POST["Post-Generation Guards"]
        G4_POST["Guard 4: Citation\nVerification"]
        G5_POST["Guard 5: Faithfulness\nScoring (NLI)"]
        G8_POST["Guard 8: Reasoning\nChain Validator\n(Rules Engine)"]
        PII_RED["PII Redaction"]
        CONSTRAIN["Constrained Output\nValidation (Pydantic)"]
    end

    subgraph FINAL["Final Response"]
        RESPONSE["📤 Structured JSON\n• Answer\n• Claims + citations\n• Exact quotes\n• Conflicts\n• Good-law warnings\n• Confidence tier\n• Disclaimer"]
    end

    CHUNKS --> S1_PROMPT
    CONFLICTS --> S1_CTX
    WARNINGS --> S1_CTX
    JURIS_TAGS --> S1_CTX
    S1_PROMPT --> S1_LLM
    S1_CTX --> S1_LLM
    S1_LLM --> S1_OUT

    S1_OUT --> MATCH
    MATCH -->|"Yes"| EXACT
    MATCH -->|"No"| FUZZY
    FUZZY -->|"Yes"| FUZZY_PASS
    FUZZY -->|"No"| FABRICATED

    EXACT --> COUNT
    FUZZY_PASS --> COUNT
    FABRICATED --> COUNT
    COUNT -->|"Yes"| ABORT
    COUNT -->|"No"| CONTINUE

    CONTINUE --> S2_INPUT
    S2_PROMPT --> S2_LLM_A
    S2_PROMPT --> S2_LLM_B
    S2_INPUT --> S2_LLM_A
    S2_INPUT --> S2_LLM_B
    S2_LLM_A --> S2_OUT_A
    S2_LLM_B --> S2_OUT_B

    S2_OUT_A --> COMPARE
    S2_OUT_B --> COMPARE
    COMPARE --> AGREED
    AGREED -->|"Yes"| TRACE
    AGREED -->|"No"| DISPUTED
    TRACE -->|"Yes"| INCLUDE
    TRACE -->|"No"| CORR_HALL

    INCLUDE --> G4_POST
    G4_POST --> G5_POST
    G5_POST --> G8_POST
    G8_POST --> PII_RED
    PII_RED --> CONSTRAIN
    CONSTRAIN --> RESPONSE

    style ABORT fill:#636e72,stroke:#2d3436,color:#fff
    style FABRICATED fill:#e94560,stroke:#c0392b,color:#fff
    style CORR_HALL fill:#e94560,stroke:#c0392b,color:#fff
    style DISPUTED fill:#f39c12,stroke:#e67e22,color:#fff
    style INCLUDE fill:#2ecc71,stroke:#27ae60,color:#fff
    style EXACT fill:#2ecc71,stroke:#27ae60,color:#fff
    style RESPONSE fill:#2ecc71,stroke:#27ae60,color:#fff
```

---

## 8. Conflict Detection & Jurisdiction Resolution

```mermaid
flowchart TB
    CHUNKS_IN["Top-10 Reranked Chunks"]

    subgraph NLI["NLI Conflict Detection"]
        PAIRS["Generate all pairs\n(max 45 pairs from 10 chunks)"]
        NLI_MODEL["DeBERTa-v3-large\n(Legal NLI fine-tuned)"]
        SCORE{"Contradiction\nScore > 0.6?"}
        NO_CONFLICT["No Conflict"]
        CONFLICT["⚠️ Conflict Detected"]
    end

    subgraph RESOLVE["Conflict Resolution"]
        RESOLVE_TYPE{"Resolution\nType?"}
        
        TEMPORAL["Temporal Resolution\nchunk_B.date > chunk_A.date?\n→ B is newer, A labeled 'superseded'"]
        
        JURISDICTIONAL["Jurisdictional Resolution"]
        J_HIER{"Jurisdiction\nhierarchy\nrank?"}
        FED_WINS["Federal Controls\n(Preemption)"]
        BINDING["Higher Court\nControls"]
        BOTH_SHOW["Same Level\n→ Show BOTH positions"]
        
        CIRCUIT_SPLIT_R["Circuit Split\n→ Flag both circuits\n→ Identify binding circuit"]
        
        UNRESOLVED["Unresolved Conflict\n→ Present both with\nfull attribution"]
    end

    subgraph GOOD_LAW_CHECK["Good-Law Verification"]
        KEYCITE["Westlaw KeyCite API"]
        INTERNAL_GRAPH["Internal Neo4j Graph\n(Fallback)"]
        
        GL_STATUS{"KeyCite\nStatus?"}
        GOOD["✅ Good Law"]
        CAUTION["⚠️ Caution\n(Distinguished/Limited)"]
        OVERRULED["🚫 Overruled\n→ REMOVE from context"]
        API_DOWN["API Down\n→ Internal graph\n→ Confidence = LOW"]
    end

    subgraph INJECT["Prompt Injection to LLM"]
        CONF_NOTICE["[CONFLICT NOTICE]\nDocs A and B conflict on X.\nPresent both positions.\nDo not choose one."]
        BAD_LAW_NOTICE["[WARNING]\nCase X overturned by Y.\nDo not rely on X."]
        SPLIT_NOTICE["[CIRCUIT SPLIT]\nCircuits disagree.\nIdentify binding authority."]
        JURIS_TAG["[BINDING / PERSUASIVE]\nTag on each source"]
    end

    CHUNKS_IN --> PAIRS
    PAIRS --> NLI_MODEL
    NLI_MODEL --> SCORE
    SCORE -->|"No"| NO_CONFLICT
    SCORE -->|"Yes"| CONFLICT
    
    CONFLICT --> RESOLVE_TYPE
    RESOLVE_TYPE -->|"Same jurisdiction\ndifferent dates"| TEMPORAL
    RESOLVE_TYPE -->|"Different\njurisdictions"| JURISDICTIONAL
    RESOLVE_TYPE -->|"Both current,\nsame jurisdiction"| UNRESOLVED
    
    JURISDICTIONAL --> J_HIER
    J_HIER -->|"Federal vs State"| FED_WINS
    J_HIER -->|"Higher vs Lower court"| BINDING
    J_HIER -->|"Parallel circuits"| CIRCUIT_SPLIT_R
    J_HIER -->|"Same level"| BOTH_SHOW

    CHUNKS_IN --> KEYCITE
    KEYCITE -->|"API OK"| GL_STATUS
    KEYCITE -->|"API Down"| INTERNAL_GRAPH
    INTERNAL_GRAPH --> GL_STATUS
    
    GL_STATUS -->|"Good"| GOOD
    GL_STATUS -->|"Caution"| CAUTION
    GL_STATUS -->|"Overruled"| OVERRULED
    GL_STATUS -->|"Unknown +\nAPI down"| API_DOWN

    CONFLICT --> CONF_NOTICE
    OVERRULED --> BAD_LAW_NOTICE
    CIRCUIT_SPLIT_R --> SPLIT_NOTICE
    GOOD --> JURIS_TAG

    style OVERRULED fill:#e94560,stroke:#c0392b,color:#fff
    style GOOD fill:#2ecc71,stroke:#27ae60,color:#fff
    style CAUTION fill:#f39c12,stroke:#e67e22,color:#fff
    style CONFLICT fill:#f39c12,stroke:#e67e22,color:#fff
    style API_DOWN fill:#636e72,stroke:#2d3436,color:#fff
```

---

## 9. Disaster Recovery — Graceful Degradation

```mermaid
flowchart TB
    subgraph COMP["Component Failure"]
        NEO4J_DOWN["Neo4j\nDown"]
        WESTLAW_DOWN["Westlaw API\nDown"]
        NLI_DOWN["NLI Model\nDown"]
        VDB_DOWN["Vector DB\nDown"]
        ES_DOWN["Elasticsearch\nDown"]
        REDIS_DOWN["Redis\nDown"]
        LLM_DOWN["Primary LLM\nDown"]
        ALL_LLM_DOWN["ALL LLM\nProviders Down"]
        RERANKER_DOWN["Reranker GPU\nDown"]
        PG_DOWN["PostgreSQL\nDown"]
    end

    subgraph RISK_ASSESS{"Can cause\nhallucination?"}
        YES_RISK["YES →\nFAIL CLOSED"]
        NO_RISK["NO →\nDEGRADE\nGRACEFULLY"]
    end

    subgraph ACTIONS["Actions"]
        BLOCK_CASE["🚫 BLOCK case law queries\nAllow statute/contract"]
        FALLBACK_GRAPH["⚠️ Fall back to internal graph\nConfidence = LOW for case law"]
        BLOCK_ALL["🚫 BLOCK ALL queries\nuntil restored"]
        BM25_ONLY["⚠️ BM25 only\nConfidence = LOW"]
        VECTOR_ONLY["⚠️ Vector only\nWarn on citation queries"]
        PASSTHROUGH["ℹ️ Pass-through\nHigher latency"]
        BACKUP_LLM["⚠️ Switch to backup\nLLM provider"]
        CACHED_ONLY["⚠️ Return cached results\nor 'Service unavailable'"]
        RAW_SCORES["⚠️ Use retrieval scores\nConfidence = LOW"]
        BLOCK_ALL_META["🚫 BLOCK ALL\nCannot enforce filters"]
    end

    NEO4J_DOWN --> YES_RISK --> BLOCK_CASE
    WESTLAW_DOWN --> YES_RISK
    YES_RISK --> FALLBACK_GRAPH
    NLI_DOWN --> YES_RISK
    YES_RISK --> BLOCK_ALL
    PG_DOWN --> YES_RISK
    YES_RISK --> BLOCK_ALL_META
    
    VDB_DOWN --> NO_RISK --> BM25_ONLY
    ES_DOWN --> NO_RISK --> VECTOR_ONLY
    REDIS_DOWN --> NO_RISK --> PASSTHROUGH
    LLM_DOWN --> NO_RISK --> BACKUP_LLM
    ALL_LLM_DOWN --> YES_RISK --> CACHED_ONLY
    RERANKER_DOWN --> NO_RISK --> RAW_SCORES

    subgraph INFRA["Multi-AZ Deployment"]
        AZ1["Primary:\nus-east-1a"]
        AZ2["Hot Standby:\nus-east-1b\n(sync replication)"]
        DR["DR Site:\nus-west-2\n(async, 15-min RPO)"]
        
        EU1["EU Primary:\neu-west-1a"]
        EU2["EU Standby:\neu-west-1b"]
        EU_DR["EU DR:\neu-central-1"]
        
        AZ1 -->|"Auto-failover\n< 30s"| AZ2
        AZ1 -->|"Manual failover\n< 15min"| DR
        EU1 -->|"Auto-failover\n< 30s"| EU2
        EU1 -->|"Manual failover\n< 15min"| EU_DR
    end

    style BLOCK_CASE fill:#e94560,stroke:#c0392b,color:#fff
    style BLOCK_ALL fill:#e94560,stroke:#c0392b,color:#fff
    style BLOCK_ALL_META fill:#e94560,stroke:#c0392b,color:#fff
    style CACHED_ONLY fill:#636e72,stroke:#2d3436,color:#fff
    style PASSTHROUGH fill:#3498db,stroke:#2980b9,color:#fff
    style BM25_ONLY fill:#f39c12,stroke:#e67e22,color:#fff
    style VECTOR_ONLY fill:#f39c12,stroke:#e67e22,color:#fff
    style BACKUP_LLM fill:#f39c12,stroke:#e67e22,color:#fff
    style RAW_SCORES fill:#f39c12,stroke:#e67e22,color:#fff
    style FALLBACK_GRAPH fill:#f39c12,stroke:#e67e22,color:#fff
```

---

## 10. Infrastructure Components Map

```mermaid
flowchart TB
    subgraph HOT["🔴 HOT PATH (Query-Time)"]
        VDB["Weaviate / Qdrant\n75M vectors × 1024-dim\n~600GB\n3× replicas"]
        ES["Elasticsearch 8.x\nBM25 index\n~200GB\n3-node cluster"]
        REDIS_C["Redis Cluster\nQuery cache +\nSemantic cache"]
        GPU_RE["GPU (T4/A10)\nCross-encoder\nReranker"]
        GPU_NLI["GPU (T4)\nNLI Models\n(Faithfulness +\nConflict)"]
    end

    subgraph WARM["🟡 WARM PATH (Supporting)"]
        PG["PostgreSQL (RDS)\nMetadata + Version Graph\n~20GB"]
        NEO["Neo4j Enterprise\nCitation Graph +\nJurisdiction Hierarchy\n~50GB"]
        WEST["Westlaw KeyCite API\nGood-law verification\n(Cached in Redis)"]
    end

    subgraph COLD["🔵 COLD PATH (Storage)"]
        S3_STD["S3 Standard\nParent chunks,\nfull-text,\nrecent audit logs"]
        S3_WORM["S3 Object Lock\n(WORM Compliance)\n7-year audit retention"]
        S3_GLACIER["S3 Glacier\nRaw originals,\nSuperseded versions\n~50TB"]
    end

    subgraph COMPUTE["⚡ COMPUTE"]
        K8S["Kubernetes Cluster\n(EKS)\nAPI servers,\nIngestion workers,\nGuard services"]
        GPU_EMB["GPU Cluster (A100 × 8)\nEmbedding at ingest\n~2000 chunks/sec"]
        LLM_A["LLM Provider A\n(Primary)\nGPT-4o / Claude"]
        LLM_B["LLM Provider B\n(Consensus)\nClaude / Gemini"]
    end

    subgraph OBS["📊 OBSERVABILITY"]
        PROM["Prometheus\nMetrics collection"]
        GRAF["Grafana\nDashboards"]
        PD["PagerDuty\nAlerting"]
        ES_AUDIT["Elasticsearch\nAudit log search"]
    end

    subgraph AUTH_INFRA["🔐 AUTH"]
        OKTA["Okta / Azure AD\nSSO + JWT"]
        MMS_I["Matter Management\nSystem (API)"]
    end

    subgraph QUEUE["📬 MESSAGING"]
        SQS["AWS SQS\nAsync ingestion\npipeline"]
    end

    K8S --> VDB
    K8S --> ES
    K8S --> REDIS_C
    K8S --> PG
    K8S --> NEO
    K8S --> GPU_RE
    K8S --> GPU_NLI
    K8S --> LLM_A
    K8S --> LLM_B
    K8S --> WEST
    K8S --> S3_STD
    K8S --> S3_WORM
    K8S --> S3_GLACIER
    
    SQS --> GPU_EMB
    GPU_EMB --> VDB
    GPU_EMB --> ES
    
    PROM --> GRAF
    GRAF --> PD
    S3_WORM --> ES_AUDIT
    
    OKTA --> K8S
    MMS_I --> K8S

    style HOT fill:#c0392b,stroke:#e74c3c,color:#fff
    style WARM fill:#f39c12,stroke:#e67e22,color:#fff
    style COLD fill:#2980b9,stroke:#3498db,color:#fff
    style COMPUTE fill:#8e44ad,stroke:#9b59b6,color:#fff
    style OBS fill:#27ae60,stroke:#2ecc71,color:#fff
```

---

## 11. 18-Month Phased Build — Gantt Chart

```mermaid
gantt
    title Law Firm RAG System — 18-Month Build Plan
    dateFormat YYYY-MM
    axisFormat %b %Y

    section Phase 0: Foundation
    Infrastructure Setup           :p0_infra, 2025-07, 2M
    Ingestion Pipeline (Layer 1-2) :p0_ingest, 2025-08, 2M
    Retrieval Stack (Layer 4-5)    :p0_retrieve, 2025-09, 2M
    Core Guard Stack (Guards 1-6)  :p0_guards, 2025-10, 1M
    Red Team Exercise #1           :milestone, rt1, 2025-11, 0d

    section Phase 1: Pilot
    Pilot Launch (100K pages)      :p1_pilot, 2025-11, 3M
    Knowledge Graph (Layer 3)      :p1_graph, 2025-11, 2M
    Westlaw KeyCite Integration    :p1_west, 2025-12, 1M
    Conflict Detection (Layer 6)   :p1_conflict, 2025-12, 1M
    Eval Suite (5K cases)          :p1_eval, 2025-11, 3M
    Lawyer Feedback Collection     :p1_feedback, 2025-11, 3M
    Pilot Exit Evaluation          :milestone, pe1, 2026-02, 0d
    Red Team Exercise #2           :milestone, rt2, 2026-02, 0d

    section Phase 2: Scale
    Full Corpus Ingest (10M pages) :p2_ingest, 2026-02, 2M
    Conditional Guards (7-9)       :p2_cond, 2026-02, 2M
    Jurisdiction Engine            :p2_juris, 2026-03, 2M
    Corpus Gap Detector            :p2_gap, 2026-04, 1M
    Expand to 3 Practice Areas     :p2_expand, 2026-04, 2M
    Eval Suite (10K cases)         :p2_eval, 2026-02, 4M
    Canary Deploy Infrastructure   :p2_canary, 2026-05, 1M
    External Security Audit        :milestone, sa1, 2026-06, 0d
    Red Team Exercise #3           :milestone, rt3, 2026-06, 0d

    section Phase 3: Full Deployment
    Firm-Wide Rollout              :p3_rollout, 2026-06, 2M
    A/B Testing Framework          :p3_ab, 2026-06, 1M
    ColBERT Evaluation             :p3_colbert, 2026-07, 2M
    UX Polish & DMS Integration    :p3_ux, 2026-06, 3M
    SOC2 Type II Prep              :p3_soc2, 2026-08, 4M
    Quarterly Re-embedding         :p3_reembed, 2026-09, 1M
    Red Team Exercise #4           :milestone, rt4, 2026-12, 0d
    Production Steady State        :milestone, prod, 2026-12, 0d
```

---

## 12. Team Structure

```mermaid
flowchart TB
    subgraph TEAM["12-Person Team"]
        TL["Tech Lead / Architect\n(System design, cross-cutting decisions)"]
        
        subgraph ENG["Engineering (7)"]
            ML1["ML Engineer 1\n(Embeddings, retrieval models)"]
            ML2["ML Engineer 2\n(NLI, classifiers, eval suite)"]
            BE1["Backend Engineer 1\n(Ingestion pipeline, OCR)"]
            BE2["Backend Engineer 2\n(API layer, retrieval stack)"]
            DEVOPS["DevOps / Infra\n(K8s, CI/CD, monitoring, DR)"]
            DATA["Data Engineer\n(ETL, databases, indexing)"]
            SEC_ENG["Security Engineer\n(Access control, pen test, WORM)"]
        end

        subgraph LEGAL["Legal Domain (3)"]
            LKE1["Legal Knowledge Eng 1\n(Eval suite, rules engine)"]
            LKE2["Legal Knowledge Eng 2\n(Preemption DB, domain model)"]
            LQA["Legal QA Analyst\n(Response auditing, feedback)"]
        end

        subgraph PROD["Product (1)"]
            PM["Product Manager / UX\n(Lawyer UI, workflow, stakeholders)"]
        end

        TL --> ENG
        TL --> LEGAL
        TL --> PROD
    end

    style TL fill:#8e44ad,stroke:#9b59b6,color:#fff
    style ENG fill:#2980b9,stroke:#3498db,color:#fff
    style LEGAL fill:#27ae60,stroke:#2ecc71,color:#fff
    style PROD fill:#f39c12,stroke:#e67e22,color:#fff
```

---

## 13. Confidence Visualization — User-Facing States

```mermaid
stateDiagram-v2
    [*] --> QueryReceived

    QueryReceived --> CacheHit: Cache match
    QueryReceived --> Processing: Cache miss

    CacheHit --> HIGH_CONF: Cached HIGH
    CacheHit --> MED_CONF: Cached MEDIUM

    Processing --> RetrievalComplete
    RetrievalComplete --> SufficiencyCheck

    SufficiencyCheck --> INSUFFICIENT: score < 0.4
    SufficiencyCheck --> PartialMode: 0.4 ≤ score < 0.7
    SufficiencyCheck --> FullGeneration: score ≥ 0.7

    PartialMode --> GuardCheck
    FullGeneration --> GuardCheck

    GuardCheck --> GuardFail: Any guard fails
    GuardCheck --> ConfidenceCalc: All guards pass

    GuardFail --> Regenerate: First failure
    GuardFail --> INSUFFICIENT: Second failure

    Regenerate --> GuardCheck: Retry

    ConfidenceCalc --> HIGH_CONF: Reranker>0.8 AND faith>0.9\nAND 0 conflicts AND ≥3 sources
    ConfidenceCalc --> MED_CONF: Reranker>0.6 AND faith>0.75\nAND ≤1 conflict
    ConfidenceCalc --> LOW_CONF: Below MEDIUM thresholds

    state HIGH_CONF {
        [*] --> ShowGreen
        ShowGreen: 🟢 HIGH CONFIDENCE\nClean answer with sources\nLawyer can proceed
    }

    state MED_CONF {
        [*] --> ShowYellow
        ShowYellow: 🟡 MEDIUM CONFIDENCE\nYellow banner with caveats\nVerify before relying
    }

    state LOW_CONF {
        [*] --> ShowRed
        ShowRed: 🔴 LOW CONFIDENCE\nRed banner (must acknowledge)\nIndependently verify
    }

    state INSUFFICIENT {
        [*] --> ShowGrey
        ShowGrey: ⬛ INSUFFICIENT\nNo answer generated\nBest sources + research suggestions
    }
```

---

## 14. Eval Suite & Continuous Improvement Loop

```mermaid
flowchart TB
    subgraph EVAL["Eval Suite (10,000 Cases)"]
        CAT1["Case Law Lookup\n(500)"]
        CAT2["Statutory Interpretation\n(500)"]
        CAT3["Contract Clause\n(500)"]
        CAT4["Multi-Hop Reasoning\n(500)"]
        CAT5["Unanswerable\n(1000)"]
        CAT6["Conflicting Sources\n(500)"]
        CAT7["Overturned Case Law\n(500)"]
        CAT8["Adversarial Traps\n(1500)"]
        CAT9["Prompt Injection\n(500)"]
        CAT10["Reasoning Traps\n(500)"]
        CAT11["Jurisdictional Traps\n(500)"]
        CAT12["Circuit Splits\n(500)"]
        CAT13["PII Responses\n(500)"]
        CAT14["Tampered Docs\n(500)"]
        CAT15["Cross-Matter\n(500)"]
    end

    subgraph GATE["Deployment Gate"]
        GATE_CHECK{"ALL criteria\nmet?"}
        CRITERIA["• Hallucination: 0/1500\n• Abstention precision: >99%\n• Citation accuracy: >99.5%\n• Injection block: 100%\n• Cross-matter leak: 0%\n• Reasoning errors: <1%"]
        DEPLOY["✅ Deploy\n(Canary → Full)"]
        REJECT["🚫 Reject\nFix & Retest"]
    end

    subgraph PROD_LOOP["Production Feedback Loop"]
        SAMPLING["5% Production\nResponse Sampling"]
        LAWYER_FB["Lawyer Feedback\n(👍/👎 + Category)"]
        WEEKLY["Weekly Review\n(Legal + ML pair)"]
        
        CONFIRMED_ERR["Confirmed Error"]
        CORPUS_GAP["Corpus Gap"]
        FALSE_POS["False Positive\n(Over-abstention)"]
        
        ADD_EVAL["Add to Eval Suite\n(Regression prevention)"]
        ADD_FINETUNE["Add to Fine-tune\nDataset"]
        DOC_ACQUIRE["Trigger Document\nAcquisition"]
        TUNE_THRESH["Adjust Thresholds"]
    end

    subgraph DRIFT["Drift Detection"]
        WEEKLY_JOB["Weekly: 1000 sampled\nqueries vs baseline"]
        JACCARD{"Jaccard\nsimilarity\n≥ 0.95?"}
        STABLE["✅ Stable"]
        DRIFT_ALERT["⚠️ Drift Alert\n→ Investigate\n→ Re-embed if confirmed"]
    end

    EVAL --> GATE_CHECK
    CRITERIA --> GATE_CHECK
    GATE_CHECK -->|"Yes"| DEPLOY
    GATE_CHECK -->|"No"| REJECT

    SAMPLING --> WEEKLY
    LAWYER_FB --> WEEKLY
    
    WEEKLY --> CONFIRMED_ERR
    WEEKLY --> CORPUS_GAP
    WEEKLY --> FALSE_POS
    
    CONFIRMED_ERR --> ADD_EVAL
    CONFIRMED_ERR --> ADD_FINETUNE
    CORPUS_GAP --> DOC_ACQUIRE
    FALSE_POS --> TUNE_THRESH

    ADD_EVAL -.->|"Grows eval suite\nover time"| EVAL
    
    WEEKLY_JOB --> JACCARD
    JACCARD -->|"Yes"| STABLE
    JACCARD -->|"No"| DRIFT_ALERT

    style DEPLOY fill:#2ecc71,stroke:#27ae60,color:#fff
    style REJECT fill:#e94560,stroke:#c0392b,color:#fff
    style DRIFT_ALERT fill:#f39c12,stroke:#e67e22,color:#fff
    style STABLE fill:#2ecc71,stroke:#27ae60,color:#fff
```

---

## Quick Reference: Which Diagram Shows What

| Diagram | What It Covers |
|---|---|
| **1. Master Overview** | All 14 layers and their relationships |
| **2. Security Perimeter** | Triple RLS, auth, rate limiting, privilege tiers |
| **3. Ingestion Pipeline** | OCR → quality gate → integrity → security scan → index |
| **4. Knowledge Graph** | Node/edge types, jurisdiction hierarchy, preemption, circuit splits |
| **5. Online Query Path** | Cache → classify → expand → retrieve → rerank → sufficiency → conflict → generate |
| **6. Guard Stack** | 6 core + 3 conditional guards, risk classification, circuit breakers |
| **7. Generation Flow** | Stage 1 (extract) → verify → Stage 2 (abstract) → consensus → post-guards |
| **8. Conflict Detection** | NLI scoring → temporal/jurisdictional/circuit split resolution → good-law check |
| **9. Disaster Recovery** | Component failure → risk assessment → fail-closed vs graceful degradation |
| **10. Infrastructure** | All services, databases, compute, monitoring, auth components |
| **11. Build Timeline** | 18-month Gantt across 4 phases with milestones |
| **12. Team Structure** | 12-person org chart: engineering, legal, product |
| **13. Confidence States** | State machine: query → processing → confidence tier → UI display |
| **14. Eval & Improvement** | Eval suite → deployment gate → production feedback → drift detection |
