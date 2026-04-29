# Chapter 16: Memory Bank

## Persistent Context for Agents

Memory Bank gives your agents **persistent, long-term memory** — dynamically generating and curating memories from conversations so interactions always feel personalized and context-aware.

---

## The Problem It Solves

Without Memory Bank:
```
User (Day 1): "I'm allergic to shellfish"
Agent: "Noted! I'll keep that in mind."

User (Day 5): "Suggest a restaurant for tonight"
Agent: "How about this great seafood place!" ← Forgot the allergy
```

With Memory Bank:
```
User (Day 1): "I'm allergic to shellfish"
Agent: "Noted! I'll keep that in mind."
[Memory Bank stores: user_shellfish_allergy = true]

User (Day 5): "Suggest a restaurant for tonight"
Agent: "Here are some great options that are shellfish-free..." ← Remembers
```

---

## How Memory Bank Works

```
Conversation Flow
       │
       ▼
┌──────────────┐
│ Memory       │ ← Extracts key facts, preferences, patterns
│ Generation   │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ Memory Curation│ ← Deduplicates, prioritizes, organizes
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ Memory Profiles│ ← High-accuracy, low-latency recall
│ (per user)    │
└──────┬───────┘
       │
       ▼
Agent retrieves relevant memories on each interaction
```

---

## Key Features

| Feature | Detail |
|---|---|
| **Dynamic memory generation** | Automatically extracts facts from conversations |
| **Memory curation** | Deduplicates, prioritizes, and organizes memories |
| **Memory Profiles** | Per-user memory stores with high-accuracy recall |
| **Low-latency retrieval** | Relevant memories injected into context in real-time |
| **Long-term persistence** | Memories persist across sessions, days, and months |

---

## Real-World Use Cases

### Personalized Shopping Agent
```
Memory Bank stores:
- User's size, color preferences, price range
- Past purchases and returns
- Brand affinities
- Gift recipients and occasions

Agent uses memories to:
- Recommend products matching style
- Suggest gifts for saved recipients
- Avoid recommending out-of-stock items user already checked
```

### Financial Controller Agent
```
Memory Bank stores:
- User's expense categories and policies
- Approval thresholds and delegation rules
- Recurring vendor patterns
- Past expense submission habits

Agent uses memories to:
- Auto-categorize expenses based on history
- Pre-fill recurring entries
- Flag anomalies against known patterns
```

### Healthcare Assistant
```
Memory Bank stores:
- Patient's medications, allergies, conditions
- Communication preferences
- Care plan milestones
- Previous symptom reports

Agent uses memories to:
- Cross-reference new symptoms with history
- Personalize communication style
- Track care plan adherence
```

---

## Enabling Memory Bank

```python
# When deploying an agent to Agent Runtime
agent = Agent(
    name="personal_shopper",
    model="gemini-3.1-pro-preview",
    instruction="You are a personalized shopping assistant.",
    memory_bank=MemoryBankConfig(
        enabled=True,
        profile_type="per_user",  # One profile per user
        retention="indefinite",    # Or set a TTL
    ),
)
```

---

## Memory Bank + Sessions

Memory Bank and Sessions are complementary:

| | **Memory Bank** | **Sessions** |
|---|---|---|
| **What** | Persistent facts and preferences | Conversation history |
| **Granularity** | Extracted key information | Raw interaction logs |
| **Retrieval** | Semantic (relevant facts only) | Sequential (full history) |
| **Use** | Personalization, context | Audit trail, continuity, CRM mapping |

**Use both.** Memory Bank for personalized intelligence. Sessions for auditability and CRM integration.

---

## Pro Tips

1. **Enable Memory Bank from day one.** It's much harder to add memory retroactively than to start with it.

2. **Review Memory Profiles periodically.** Memories can drift or become stale. Implement a review/cleanup process.

3. **Respect privacy.** Memory Bank stores user data. Ensure your privacy policy covers persistent AI memory. Give users the ability to view and delete their stored memories.

4. **Use custom session IDs for CRM mapping.** Sessions support custom IDs — use your CRM's contact ID to link AI sessions directly to customer records.

---
## Workbook: Memory Design for Your Product

### EXERCISE: What Should Your Agent Remember?

List everything your agent should know about a user:

```
Must remember (critical for function):
  1. ___________________________________
  2. ___________________________________
  3. ___________________________________

Nice to remember (improves experience):
  1. ___________________________________
  2. ___________________________________
  3. ___________________________________

Must NOT remember (privacy/safety):
  1. ___________________________________
  2. ___________________________________
```

### PLAN: Memory Bank Configuration

```
Profile type: per_user / per_session / shared
Retention: indefinite / 30d / 90d / custom: ___
Privacy controls needed: ________________________
User memory deletion mechanism: Y / N → How: ________________________________________
```

### CHECKLIST: Memory Privacy
- [ ] I've identified what data to persist
- [ ] I've identified what data NOT to persist
- [ ] I have a user data deletion mechanism
- [ ] My privacy policy covers AI memory storage
- [ ] I've set a TTL or retention policy

### ACTION ITEM
- [ ] Draft your Memory Bank schema in `my-workbook/ch16-memory-design.md`
- [ ] Include what to remember, what NOT to remember, and retention policy
