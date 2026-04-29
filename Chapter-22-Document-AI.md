# Chapter 22: Document AI

## Structured Data from Unstructured Docs

Document AI is Google's document processing and understanding platform — transforming unstructured data from documents into structured data suitable for databases, analytics, and AI applications.

---

## Key Capabilities

| Feature | Detail |
|---|---|
| **OCR** | Text extraction from scanned documents, PDFs, images |
| **Form parsing** | Key-value pair extraction from forms |
| **Table extraction** | Structured data from tables in documents |
| **Entity extraction** | Named entities, dates, amounts, addresses |
| **Document classification** | Categorize documents by type |
| **Document splitting** | Split multi-doc PDFs into individual documents |
| **Custom models** | Train on your specific document formats |

---

## Pre-Built Processors

| Processor | Document Type |
|---|---|
| **Expense** | Receipts, invoices |
| **Invoice** | Supplier invoices |
| **Contract** | Legal agreements |
| **Identity** | Passports, driver's licenses, IDs |
| **Bank statement** | Financial statements |
| **Tax forms** | W-2, 1099, 1040 |
| **Healthcare** | Medical records, claims |
| **Lending** | Loan applications, financial docs |
| **Custom** | Your specific document formats |

---

## Integration with Agent Platform

Document AI is a powerful tool for agents that need to process documents:

```python
from google.cloud import documentai

# Agent uses Document AI to extract invoice data
docai_tool = Tool.from_function(
    name="process_invoice",
    description="Extract structured data from invoice PDFs",
    function=process_invoice_with_docai,
)

agent = Agent(
    name="accounts_payable",
    model="gemini-3.1-pro-preview",
    instruction="Process incoming invoices. Extract vendor, amount, due date, and line items.",
    tools=[docai_tool],
)
```

---

## Common Product Patterns

### Pattern 1: Invoice Processing Pipeline
```
1. Email/PDF → Document AI (extraction)
2. Structured data → Validation agent
3. Validated data → ERP system
4. Exceptions → Human review queue
```

### Pattern 2: Document QA System
```
1. Upload documents → Document AI (OCR + extraction)
2. Extracted text → BigQuery (storage + indexing)
3. User asks question → Agent Search (retrieval)
4. Agent generates grounded answer with citations
```

### Pattern 3: Compliance Checker
```
1. Contract PDF → Document AI (extraction)
2. Key clauses → Agent (reasoning)
3. Agent checks against compliance rules
4. Flagged issues → Human review
```

---

## Pro Tips

1. **Use pre-built processors before building custom.** Google's pre-trained processors handle common document types out of the box. Only build custom models for truly unique formats.

2. **Human-in-the-loop for edge cases.** Document AI is highly accurate but not perfect. Route low-confidence extractions to human reviewers.

3. **Combine with Gemini for understanding.** Document AI extracts the data. Gemini reasons about it. Together they form a complete document understanding system.

4. **Batch processing for scale.** Use Document AI's batch processing API for large document sets — it's more cost-effective than individual processing.

---
## Workbook: Document Processing Strategy

### DECISION: Document AI or Gemini?
```
My product processes:
Structured forms/invoices?    Y / N → Document AI
Unstructured documents?       Y / N → Gemini + grounding
Both?                         Y / N → Document AI for extraction, Gemini for reasoning

Document types I handle:
1. _______________ → Processor: ____________
2. _______________ → Processor: ____________
3. _______________ → Processor: ____________
```

### CHECKLIST: Document Processing Pipeline
- [ ] Document types identified
- [ ] Pre-built processor selected or custom model planned
- [ ] Human-in-the-loop for low-confidence extractions
- [ ] Integration with my agent pipeline designed
- [ ] Batch processing configured for scale

### ACTION ITEM
- [ ] Document your document processing pipeline in `my-workbook/ch22-document-pipeline.md`
