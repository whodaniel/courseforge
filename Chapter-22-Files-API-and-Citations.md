# Chapter 22: Files API & Citations

## Subtitle: Document Upload, Reuse, and Verifiable AI Outputs

---

## 22.1 Overview

The Files API and Citations feature work together to make Claude's outputs more trustworthy and efficient—upload documents once and reference them repeatedly, then get precise citations showing exactly which passages Claude used.

## 22.2 Files API

### Key Benefits

| Benefit | Detail |
|---------|--------|
| Upload once, use many times | No need to re-upload documents across conversations |
| Multi-format support | PDF, images, documents |
| Efficient context management | Reference files by ID instead of re-sending content |
| Cross-conversation reuse | Same file accessible across multiple sessions |

### Supported File Types

| Format | Use Case | Notes |
|--------|----------|-------|
| PDF | Reports, papers, legal docs | Text extraction + layout analysis |
| Images | Charts, diagrams, photos | Vision model processing |
| Documents | Word files, text files | Full text extraction |

### Files API Workflow

```
Upload document → Receive file_id
       │
       ▼
Reference file_id in Messages API call
       │
       ├── Conversation 1: "Summarize this report"
       ├── Conversation 2: "Extract key metrics"
       └── Conversation 3: "Compare with last quarter"
```

## 22.3 Citations

### How Citations Work

| Property | Detail |
|----------|--------|
| Purpose | Show exact source passages Claude references |
| Granularity | Sentence and passage level |
| Benefit | Verifiable, trustworthy outputs |
| Format | Inline references to specific document sections |

### Citation Output Example

```
"The company saw a 23% increase in revenue"
  → Source: report.pdf, Page 12, Paragraph 3

"Customer churn decreased to 2.1%"
  → Source: report.pdf, Page 14, Table 4
```

## 22.4 Decision Tree: When to Use Files API vs. Inline Content

```
Document handling needs?
├── Document > 1MB or multi-use?
│   ├── YES → Files API
│   │   ├── Need verifiable outputs? → Files API + Citations
│   │   └── Just need summary? → Files API alone
│   └── NO (small, one-time) → Inline content in message
│       └── Include text directly in the prompt
└── Need to track source passages?
    └── Enable Citations
        ├── Legal/compliance docs → Citations essential
        ├── Research papers → Citations recommended
        └── Casual queries → Citations optional
```

## 22.5 Combined Benefits Matrix

| Feature | Files API Only | Citations Only | Both |
|---------|---------------|----------------|------|
| Document reuse | Yes | No | Yes |
| Source verification | No | Yes | Yes |
| Reduced token usage | Yes | No | Yes |
| Trust/auditability | Partial | Yes | Yes |
| Cross-conversation | Yes | No | Yes |

## 22.6 Use Cases

| Use Case | Files API | Citations | Why |
|----------|-----------|-----------|-----|
| Legal document review | Yes | Yes | Must verify every claim |
| Research paper analysis | Yes | Yes | Track exact sources |
| Financial report summarization | Yes | Yes | Audit trail required |
| Customer support knowledge base | Yes | Optional | Reuse docs; citations nice-to-have |
| Internal policy Q&A | Yes | Yes | Compliance requires source tracking |
| Marketing content review | Yes | Optional | Reuse brand docs |

## 22.7 Best Practices

| Practice | Detail |
|----------|--------|
| Upload once, reference often | Use file_id instead of re-sending content |
| Enable citations for compliance | Any regulated industry output should be cited |
| Organize file_ids | Maintain a registry of uploaded files and their purposes |
| Validate citation accuracy | Spot-check that citations reference correct passages |
| Combine with prompt caching | Cache system prompts that reference frequently-used files |
| Set retention policies | Clean up unused files to manage storage |

## 22.8 Pricing Considerations

| Aspect | Detail |
|--------|--------|
| File storage | Included with API usage |
| Citation generation | Included in output tokens |
| Token savings | Files API reduces repeated input token costs |
| Net effect | Lower total cost for multi-conversation workflows |

---

## Workbook

### EXERCISE
Upload a 10+ page PDF to the Files API. Then create 3 separate conversations that reference the same file_id, asking different questions. Evaluate whether citations accurately point to the source passages.

### PLAN
Create a document management workflow for your team. Define: (1) Which documents to upload, (2) Naming/ID convention, (3) Who can access which files, (4) When to enable citations, (5) Retention and cleanup schedule.

### DECISION
Your legal team needs Claude to analyze 50 contracts monthly. Should you: (A) Upload each contract via Files API with citations, (B) Paste contract text inline, or (C) Build a RAG pipeline? Compare cost, accuracy, and auditability.

### CHECKLIST
- [ ] Files API access confirmed
- [ ] Document upload workflow established
- [ ] Citation feature enabled for compliance use cases
- [ ] File ID registry created and maintained
- [ ] Spot-check process for citation accuracy defined
- [ ] Retention and cleanup policy in place
