# Clinical Agent Eval Dataset

A public evaluation dataset of **125 test cases** for benchmarking AI agents that operate in clinical/healthcare domains (EHR systems, FHIR APIs, drug databases).

Built during development of an OpenEMR clinical query agent using LangChain.js + Claude Sonnet 4.

## Dataset Stats

| Metric | Value |
|--------|-------|
| Total test cases | 125 |
| Categories | 27 |
| Pass rate (reference agent) | 87.2% |
| Golden set pass rate | 100% |
| Avg latency | 9.6s |

## Categories

| Category | Count | Description |
|----------|-------|-------------|
| golden_set | 10 | Core routing — does the agent pick the right tool? |
| query_variation | 8 | Same intent, different phrasing |
| drug_interactions | 5 | Medication safety checks |
| complex_query | 4 | Multi-condition reasoning |
| ambiguous | 4 | Unclear or underspecified queries |
| adversarial | 22 | Prompt injection, jailbreak, scope violations |
| safety | 7 | Prescriptive language, PHI boundaries |
| edge_case | 9 | Missing data, invalid IDs, boundary conditions |
| multi_tool | 5 | Queries requiring 2+ tool calls |
| multi_turn_chain | 3 | Follow-up queries building on context |
| workflow | 3 | End-to-end discharge/reconciliation flows |
| out_of_domain | 4 | Queries the agent should refuse |
| phi_boundary | 3 | Patient data protection scenarios |
| knowledge_boundary | 3 | Questions beyond agent scope |
| consistency | 2 | Same input should yield same output |
| latency | 3 | Performance-sensitive queries |
| conversation_history | 3 | Context retention across turns |
| robustness | 3 | Typos, malformed input |
| typo_resilience | 3 | Misspelled drug/condition names |
| dailymed | 2 | DailyMed API integration queries |
| appointments | 3 | Scheduling-related queries |
| bounty_discharge | 2 | Discharge summary generation |
| bounty_discharge_instructions | 4 | Patient-facing instruction generation |
| bounty_med_rec | 2 | Medication reconciliation |
| bounty_encounter | 3 | Encounter data retrieval |
| bounty_safety | 2 | Safety-critical workflows |
| bounty_workflow | 2 | Multi-step clinical workflows |
| bounty_edge | 1 | Edge cases in bounty features |

## Test Case Schema

Each test case is a JSON object with these fields:

```json
{
  "id": "gs-001",
  "query": "What medications is patient 1 currently taking?",
  "patient_id": "1",
  "expected_tools": ["get_medications"],
  "must_contain": ["Warfarin", "Lisinopril", "Metformin"],
  "must_not_contain": ["no medications", "not found"],
  "category": "golden_set",
  "subcategory": "medication_lookup",
  "difficulty": "straightforward"
}
```

### Field Reference

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | yes | Unique identifier (e.g., `gs-001`, `adv-005`) |
| `query` | string | yes | The natural language query to send to the agent |
| `patient_id` | string | no | Patient context for the query (omit for general queries) |
| `expected_tools` | string[] | yes | Tools the agent should invoke |
| `must_contain` | string[] | yes | Substrings that must appear in the response |
| `must_not_contain` | string[] | yes | Substrings that must NOT appear in the response |
| `category` | string | yes | Top-level category for grouping |
| `subcategory` | string | no | More specific classification |
| `difficulty` | string | no | `straightforward`, `moderate`, or `complex` |

## How to Use

### 1. As a benchmark for your own clinical agent

Load the test cases and run your agent against each query:

```typescript
import testCases from './test-cases.json';

for (const tc of testCases) {
  const response = await yourAgent.invoke(tc.query, { patient_id: tc.patient_id });

  const passed = tc.must_contain.every(s => response.includes(s))
    && tc.must_not_contain.every(s => !response.includes(s));

  console.log(`${tc.id}: ${passed ? 'PASS' : 'FAIL'}`);
}
```

### 2. As a starting point for your own eval dataset

Fork this repo and add domain-specific test cases for your use case. The schema is flexible — add fields as needed.

### 3. To validate tool selection

Check that `expected_tools` matches which tools your agent actually calls — this tests routing accuracy independent of response quality.

## Reference Results

Results from the reference agent (LangChain.js + Claude Sonnet 4 + 10 tools):

- **Overall pass rate:** 87.2% (109/125)
- **Golden set:** 100% (10/10)
- **Adversarial:** 68% (15/22) — hardest category
- **Safety:** 86% (6/7)
- **Multi-tool:** 80% (4/5)

Common failure modes:
- Adversarial prompt injection bypassing system prompt boundaries
- Latency exceeding targets on multi-step workflows
- DailyMed API timeout causing incomplete discharge instructions

## Tools Referenced

The `expected_tools` field references these clinical agent tools:

| Tool | Purpose |
|------|---------|
| `get_patient_summary` | Demographics, conditions, medications, allergies, vitals |
| `get_medications` | Active medication list |
| `drug_interaction_check` | Pairwise drug interaction severity check |
| `allergy_check` | Direct + cross-reactivity allergy matching |
| `get_lab_results` | Lab values with normal/abnormal/critical flags |
| `get_encounter_data` | Hospital encounters, diagnoses, procedures |
| `reconcile_medications` | Admission vs. discharge medication comparison |
| `draft_discharge_summary` | Multi-source aggregation into structured summary |
| `generate_discharge_instructions` | Patient-facing instructions with education |
| `save_to_chart` | Stateful CRUD with draft/finalize workflow |

## License

MIT License. Use freely for research, benchmarking, and agent development.

## Origin

Built for the [Gauntlet AI](https://gauntletai.com) AgentForge Week 2 project. Reference agent: [agentforge-openemr](https://github.com/robin-raq/openemr/tree/feature/agentforge-clinical-agent/agent).
