# Case Support Copilot: architecture

How the system is put together, the decisions behind it, what it costs to run, and where its limits are.

## 1. What the system is

Case Support Copilot is an AI system that handles the first pass on customer support tickets. A ticket arrives through a FastAPI endpoint; the system searches a runbook knowledge base for the closest matching procedure, triages the ticket (category, priority and if human review is needed), and then sends an automated reply through the CRM or routes it to a human review queue. A similarity gate sits in front of LLM generation. If no runbook matches close enough (below the 0.65 similarity threshold, set in configuration), the ticket goes to a human without the model generating anything, which keeps the path low cost and the risky path under human review. The second half of the system is the evaluation harness that proves the first half works. A 50-case golden set is scored by an independent LLM judge, and every run is checked against fixed quality floors before its results count.

The first four stages of the diagram are the product tier. The fifth stage holds the audit telemetry and the evaluation harness, the second tier described in section 3.

```mermaid
flowchart TD
    %% Node Definitions & Shapes
    USER([User / Ticket Ingestion])
    
    subgraph Ingestion ["1. Defensive Ingestion & Sanitization"]
        P_IN{Pydantic Inbound Contract}
        CLEAN[Whitespace Strip & Normalization]
        IN_REJECT[Reject & Alert Source: 400 Bad Request]
    end

    subgraph Retrieval ["2. Grounded Retrieval (RAG)"]
        KB[(Chunked Hybrid Retrieval: 10 Runbooks<br/>gemini-embedding-001 + BM25)]
        V_GATE{Similarity Score >= 0.65?}
        DEFLECT[Deflection Guardrail: No KB Match]
    end

    subgraph Inference ["3. Tiered Inference & Schema Validation"]
        LLM1[Primary Tier: Gemini 3.5 Flash-Lite + Enforced Schema]
        GATE1{Primary Call Succeeded?}
        LLM2[Fallback Tier: Gemini 3.8 Flash + Enforced Schema]
        GATE2{Fallback Call Succeeded?}
        FAIL[Unhandled Error Surfaces to Caller]
    end

    subgraph Egress ["4. Egress Validation & Resolution"]
        P_OUT[Pydantic Outbound Contract: TriageOutput]
        DISPATCH{Any gate trips?<br/>escalate / confidence / margin / multi-issue}
        AUTO_ACTION[Autonomous Tool Dispatch: AUTOMATED_CRM - Mock]
        HITL[Human-in-the-Loop Review Queue]
        USER_SLA[SLA Notice: 2h High Priority / 24h Standard]
    end

    subgraph Observability ["5. Audit Telemetry & Offline Evals"]
        AUDIT[(Append-Only JSONL Audit Stream)]
        EVAL[Offline LLM-as-a-Judge Eval Harness<br/>Judge: OpenAI gpt-6.1-sol]
    end

    %% Workflow Connections
    USER --> P_IN
    P_IN -->|Schema Valid| CLEAN
    P_IN -->|Malformed Payload| IN_REJECT
    
    CLEAN --> KB
    KB --> V_GATE
    V_GATE -->|Grounded Context Found| LLM1
    V_GATE -->|No Relevant Context| DEFLECT
    
    LLM1 --> GATE1
    GATE1 -->|Success| P_OUT
    GATE1 -->|API Error Only| LLM2
    
    LLM2 --> GATE2
    GATE2 -->|Success| P_OUT
    GATE2 -->|Error - No Second Fallback| FAIL
    
    P_OUT --> DISPATCH
    DISPATCH -->|Yes| AUTO_ACTION
    DISPATCH -->|No| HITL
    DEFLECT --> HITL
    HITL --> USER_SLA
    
    %% Telemetry Logging Streams (Dotted lines)
    P_IN -.-> AUDIT
    V_GATE -.-> AUDIT
    GATE1 -.-> AUDIT
    GATE2 -.-> AUDIT
    P_OUT -.-> AUDIT
    HITL -.-> AUDIT
    AUDIT --> EVAL

    %% Styling
    classDef boundary fill:#e3f2fd,stroke:#1565c0,stroke-width:2px;
    classDef fallback fill:#ffebee,stroke:#c62828,stroke-width:2px;
    classDef data fill:#ede7f6,stroke:#4527a0,stroke-width:2px;
    classDef success fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;

    class P_IN,V_GATE,GATE1,GATE2,DISPATCH boundary;
    class IN_REJECT,DEFLECT,LLM2,HITL,USER_SLA,FAIL fallback;
    class KB,AUDIT,EVAL data;
    class AUTO_ACTION,P_OUT success;
```

## 2. Request flow

A sample ticket enters the pipeline through the intake API (POST /tickets), carrying a ticket ID assigned at case creation by the system of record. In this demo the sample payloads carry pre-assigned IDs standing in for the CRM, and the pipeline only reads the ID, defaulting to "UNKNOWN_ID" if one is missing. If the payload doesn't meet the schema, the API returns a 400 with the specific field errors for the caller to correct. The ticket is then embedded, converted to a vector by the embedding model and matched against the knowledge base; the closest match gets a similarity score. If the score is above the 0.65 threshold, the ticket and the supporting KB doc are passed to the LLM for triage. If it is below threshold, the ticket is sent to a human review queue without model generation. The LLM categorizes the ticket based on the KB doc, assigns a priority, and dispatch sends it to the appropriate place, either an automated CRM reply or the human queue. If the primary LLM errors, a backup LLM is used to keep the pipeline healthy. Telemetry is recorded at every stage (ingestion, retrieval, triage, and execution) with the ticket ID, status, and latency. Separately, the evaluation harness's LLM judge scores how well the LLM performed on the triage and reply outputs.

## 3. The evaluation tier

The evaluation happens using an LLM (in this case GPT-6.1 Sol) as a judge. The current demonstration is a 50-case golden set that was run through the pipeline, however, in production real world tickets would be used. A GPT LLM is used instead of Gemini to avoid own family bias. The eval LLM uses two different rubrics, one to evaluate triage (ensure category, priority, action-needed and issue completeness) to protect from drift and improper categorization. The second rubric evaluates the draft response to the customer to ensure it is grounded, accurate, actionable and of the proper tone. Routing accuracy is measured separately by the benchmark, which compares the pipeline's routing against the golden set's expected outcomes, a deterministic check rather than a judge's opinion. Every run is checked against fixed quality floors: routing accuracy of at least 80 percent, a reply judge score of at least 2.7, and a triage judge score of at least 3.8. In the most recent full run, on November 2, 2026, the system scored 86 percent routing accuracy, a reply score of 3.27, and a triage score of 4.42, passing all three floors. A judge result counts as a pass at an overall score of 4 or above; the original bar was a perfect 5, lowered on October 30, 2026 after replay variance was measured, and pass-at-5 is still reported alongside so the stricter number stays visible.

## 4. Key decisions

**Intake is a scoped API with one contract owner.** The FastAPI endpoint exposes process_inbound_ticket, the intake path that validates and triages a single ticket. The fuller run_pipeline, which wraps retrieval and execution around the same core, is not exposed over HTTP; if it is ever served, its natural shape is submit, job, poll rather than a synchronous request. One contract owner means schema violations answer their own 400s at the boundary, and nothing downstream has to guess what a valid ticket looks like.

**A measured signal can veto the model.** Dispatch automates a ticket only when four conditions hold together: the model's confidence clears its threshold, the category is not one that always requires a human, the ticket raises a single issue, and the retrieval margin clears its floor. The margin condition is the deliberate one. Measured on the golden set on October 27, 2026, every category error sat at the bottom of the margin distribution while carrying self-reported confidence of 0.95. The model's own number could not be trusted to catch its own mistakes, so dispatch also checks a number the model does not control.

**Some categories never automate.** Feature requests, auth and SSO provisioning, data export compliance, and out-of-scope tickets route to human review regardless of scores. The cost of a wrong automated answer in those categories is not symmetric with the cost of a human review, so the decision is made by category, in advance, rather than by score at runtime.

**Thresholds live in config, not code.** The similarity threshold, the confidence threshold, and the margin floor are values in one committed config.py, overridable by environment. The threshold lives in config, not code, because it is a business decision: a stakeholder owns the number; engineering owns the mechanism. Model IDs live in the same file. Secrets live only in a gitignored .env, never in the repository.

**The judge is not the generator's family.** Evaluation uses GPT-6.1 Sol to judge a Gemini generator. A judge from the same model family would risk grading its own family's habits as correct, so the independence is structural rather than procedural. The pass bar was set with the same intent, and then moved on evidence: a judge result originally counted as a pass only at an overall score of 5, until identical replays showed real variance and the bar was lowered to 4 or above on October 30, 2026, with pass-at-5 still reported alongside, so the change reads as a deliberate choice rather than a hidden leniency.

**Telemetry is written for the repository it can safely live in.** Every stage emits a structured event, but the live log is gitignored, because its details carry fields such as customer email and a log that cannot be committed cannot be reviewed. A scrubbed sample with invented values is committed instead, so the shape of the telemetry is public and the contents never are.

**The public repository is a filtered copy.** The working repository stays private. The public one carries the capstone's history only, checked clean of secrets, so what a reviewer sees is exactly what was chosen for them to see.

## 5. Cost

*All figures from the instrumented run of November 2, 2026, at prices as of that date.*

Cost is instrumented because the design questions turned out to be cost questions. The gate-before-generation shape means a deflected ticket costs an embedding call and nothing else: on the November 2 run, a deflected ticket cost $0.000009 against $0.000814 for an automated one, about 1 percent. The similarity gate is a cost feature, not only a quality one, because every ticket it turns away is a generation that never gets billed.

The evaluation run costs more than the work it evaluates. One full run of the 50-case golden set cost $0.3121: the judge accounted for $0.2845 of it (91 percent), the generator $0.0264, and embeddings $0.0012. Proving the system works costs more than ten times what the system itself costs to run, and that ratio shapes how often proof is affordable.

That ratio is also why the regression gate runs on demand. Projected across daily runs, one evaluation costs $9.36 per 30 days, spent whether or not anything changed. The gate therefore runs as part of the eval harness when a change warrants it, not on a schedule. Cost instrumentation turned a scheduling question into an arithmetic one, and the arithmetic said no.

## 6. Limitations

**The confidence the model reports does not predict its errors.** Measured on the golden set, the tickets the pipeline categorized wrongly carried self-reported confidence of 0.95, the same as its correct answers. Dispatch therefore does not rely on confidence alone: the retrieval margin, a number the model does not control, can veto an automation the model was sure about. Two weaknesses remain inside that fix. The confidence condition is still one of the four dispatch gates, and it has never once been the condition that saved a ticket; it is retained as cheap insurance against a failure the golden set does not contain, an unambiguous retrieval paired with an incoherent ticket, not as a protection with a track record. And the margin floor itself was calibrated on the same 50 cases it is now judged against, so its clean separation of errors from correct answers may be partly a property of that sample. A held-out calibration set, or production volume, is what would turn the floor from a fitted value into a measured one.

**The knowledge base is queried twice for every ticket.** The pipeline retrieves once to test deflection and again when the ticket runs in full, so a 50-case evaluation makes 86 embedding calls rather than 50. At the current scale the waste is priced in section 5 and rounds to nothing; embeddings were $0.0012 of the run. The wart is structural rather than financial: a redundant call on the hot path that real volume would eventually charge for.

**The knowledge base is ten synthetic documents.** The runbook corpus was written for this system, so retrieval operates on clean, well-separated procedures. A production knowledge base is larger, older, and full of near-duplicates, and both the similarity scores and the margin distribution would shift under it. The thresholds in config are calibrated to this corpus; against a real one they would need recalibration, not transfer.

**One judge is one model's opinion.** Every quality score in the evaluation tier comes from a single judge model. The judge is independent of the generator's family, which removes the obvious bias, but nothing bounds the judge's own. A second judge, or human spot checks on a sample, would. Section 5 shows why that is not a free addition: the judge is already 91 percent of the cost of a run.

**The first perfect score was doubly accidental.** The benchmark's first 100 percent, on October 20, 2026, came from a system with two defects that happened to cancel out on a ten-case set. Two runbook files carried an invisible character at the end of their filenames, so the indexer skipped them and the knowledge base silently held eight documents instead of ten, the SSO runbook among the missing. Separately, the escalation gate compared triage categories against a hand-written list in which several labels did not match the values the model actually emits, so the category check never fired. The one SSO case in the set expected human review and received it, not because the gate worked but because an unmatchable ticket deflects to a human anyway. Re-running with the full index dropped routing accuracy to an honest 90 percent, which exposed the dead gate; fixing the gate produced the first earned 100 percent, on October 27. The episode is recorded here because it set the quoting discipline for every number in this document: a score is only cited with the state of the system that produced it.
