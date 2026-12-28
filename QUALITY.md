# Engineering and quality assurance case study

## Testing strategy
The Invoice Auditor's documented development baseline recorded 566 passing automated tests across business rules, data validation, risk analysis, anomaly detection, currency precision, exports and reporting. Test data was synthetic.

## Accuracy first
Financial calculations require consistent rounding and missing-value handling. The project tested 1,511,020 equivalence comparisons without observed mismatch in the recorded precision verification. This does not guarantee correctness for every possible future input.

## Benchmarking
The large-scale benchmark used 102,702 invoices. Median whole-application execution time improved from 47.06 seconds to 42.09 seconds (10.57%). The rule-based audit component improved by 86.01%; that number is not the whole-system speedup. One experimental optimization was rejected after regression testing revealed a behavior change.

## Practical workflow
- Translate business requirements into testable rules.
- Prepare synthetic inputs with known discrepancies and edge cases.
- Run automated tests and inspect output against expectations.
- Investigate failures and reject changes that break established behavior.
- Document benchmark conditions, results and remaining limitations.

## Limitations
This independent, AI-assisted development project is not a certified auditing system. Risk scores and machine-learning findings require human review. Benchmark results depend on the environment and dataset. The historical automated baseline did not establish comprehensive browser-level coverage. The public demo is a separate illustration, not the software's proprietary engine.
