# 06. Success metrics, risks and roadmap

## Success metrics

No results are claimed. These are the measures a pilot would track.

| Metric | Definition |
|---|---|
| Time to decision | Median time from complete application to decision |
| Review time per case | Underwriter minutes per case, before and after the review pack |
| Extraction accuracy | Fields extracted correctly / fields checked, by field type |
| Reproducibility | Share of re-run scores identical to the original (target: 100%) |
| Override rate | Share of decisions where the underwriter overrode the scorecard, and why |
| Explanation clarity | Reader comprehension in plain-language review sessions |
| Portfolio outcomes | Repayment performance of approved merchants. Only measurable with real lending, outside this repository |

**Guardrail metrics:** zero automated decisions, zero decisions without reason codes.

## Risks and limitations

| Risk | Impact | Mitigation |
|---|---|---|
| Scorecard miscalibrated | Bad approvals or unfair declines | Calibrate on real data with credit risk ownership, monitor, version and review |
| Bias through proxy factors | Unfair outcomes, regulatory exposure | Proxy review checklist, outcome monitoring by segment |
| Extraction errors | Wrong inputs reach the score | Confidence thresholds, validation rules, human confirmation of low-confidence fields |
| LLM summary misstates evidence | Underwriter misled | Citation constraint, post-check, summary shown beside source data |
| Reviewer deference to the score | Automation bias | Require reason codes, track override rate, show factor detail not only the total |
| Regulatory non-compliance | Legal and reputational harm | Compliance review before any real-world use |
| Mistaken for a working lender | Reputational harm | Design-stage label in every document |

## Roadmap

| Phase | Focus | Exit criterion |
|---|---|---|
| **0. Design** (current) | Problem framing, PRD, architecture, scorecard structure | Docs reviewed |
| **1. Specification** | Reason-code catalogue, rule set, data dictionary | Each reason code maps to a factor or rule |
| **2. Scorecard prototype** | Deterministic scoring function with tests on synthetic applicants | Reproducibility test passes |
| **3. Extraction experiment** | LLM extraction on synthetic documents with accuracy measurement | Accuracy reported per field, including failures |
| **4. Review pack prototype** | Evidence summary with citation check | Unsupported-claim rate measured |
| **5. Expert review** | Walkthrough with someone from credit risk or underwriting | Written feedback incorporated |
