# Technical Backlog

Engineering and infrastructure work items — distinct from product ideas in [Future Ideas](Future_Ideas.md). Many trace directly to the debt register in [Technical Debt](../02_Architecture/Technical_Debt.md).

---

## Backlog

| ID | Item | Type | Priority | Debt ref |
|----|------|------|----------|----------|
| T-01 | Migrate SQLite → PostgreSQL | Infra | High | TD-01 |
| T-02 | Introduce Airflow orchestration | Infra | High | TD-02 |
| T-03 | Parser fixture tests for all sources | Quality | High | TD-03 |
| T-04 | Expand unit test coverage (normalize/score/dedup) | Quality | High | TD-04 |
| T-05 | Standardize geocoding + caching | Data | Medium | TD-05 |
| T-06 | Canonical schema versioning + migrations | Data | Medium | TD-06 |
| T-07 | Alert-dedup ledger | Feature | Medium | TD-07 |
| T-08 | Centralized secrets handling | Security | Medium | TD-08 |
| T-09 | CI/CD pipeline (lint, test, deploy) | Infra | Medium | TD-09 |
| T-10 | Observability stack (metrics/dashboards) | Infra | High | TD-10 |
| T-11 | Docker packaging | Infra | Medium | [Docker Strategy](../11_Operations/Docker_Strategy.md) |
| T-12 | Labeled dedup dataset + eval harness | ML/Data | Medium | [Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md) |
| T-13 | DQ rules as versioned config / framework | Data | Medium | [Data Quality](../07_Data_Engineering/Data_Quality.md) |
| T-14 | Backup + retention automation | Ops | Medium | [Backup Strategy](../11_Operations/Backup_Strategy.md) |
| T-15 | Feedback event schema | Data | Medium | [Future Scoring Improvements](../06_Scoring/Future_Scoring_Improvements.md) |

---

## Sequencing

```mermaid
flowchart LR
    T03[Fixture tests] --> T04[Unit coverage]
    T10[Observability] --> T02[Airflow]
    T01[PostgreSQL] --> T02
    T09[CI/CD] --> T11[Docker]
    T11 --> T01
    T05[Geocoding] --> T12[Dedup eval]
    T15[Feedback schema] -.enables.-> ML[Learned scoring]
```

Rationale:
- **Testing + observability first** — you can't safely migrate infra you can't verify or see.
- **CI/CD + Docker** underpin the PostgreSQL/Airflow/cloud moves.
- **Feedback schema** unlocks the entire learned-scoring track.

---

## Capacity policy

Each sprint reserves capacity for **at least one High-priority technical item**, per the policy in [Technical Debt](../02_Architecture/Technical_Debt.md). This prevents debt accumulation from outpacing features.

---

## Definition of done (technical items)

- [ ] Change is tested and observable.
- [ ] Docs updated (contracts, ADRs, debt register) per [Documentation Prompts](../08_AI_Prompts/Documentation_Prompts.md).
- [ ] No new undocumented debt introduced.
- [ ] Rollback path exists for infra changes.

---

## Related documents

- [Technical Debt](../02_Architecture/Technical_Debt.md)
- [Future Ideas](Future_Ideas.md)
- [CI/CD](../11_Operations/CI_CD.md)
- [Docker Strategy](../11_Operations/Docker_Strategy.md)

> **TODO:** Link each item to a tracked issue and assign target sprints once capacity is known.
