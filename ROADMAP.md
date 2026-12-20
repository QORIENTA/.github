# Engineering roadmap

This roadmap covers QORIENTA’s [public tools](https://qorienta.com/tools). Future items are proposals with no committed release dates.

## Available for evaluation

- [ML-KEM sizing SDK](https://github.com/QORIENTA/QORIENTA) compares two JSON formats against a byte budget. [Version 1.1.0](https://github.com/QORIENTA/QORIENTA/releases/tag/v1.1.0) measures extra fields locally and includes Python and Go examples.
- [Quantum Lab](https://qorienta.com/lab) includes browser experiments with temporary keys.
- [Inside a quantum computer](https://qorienta.com/lab/quantum-computer) demonstrates a superconducting system as an interactive 3D cutaway.
- [SatoshiQuantum simulator](https://qorienta.com/lab/simulator) compares two approval policies on the same event timeline to show how expiry affects decisions.
- [Quantum Security Toolkit](https://qorienta.com/toolkit) combines migration priorities, raw byte limits and approval timing in a local report.
- [Record size benchmarks](https://github.com/QORIENTA/quantum-security-benchmarks) compare six JSON records with and without a version field.

## Plan an evaluation

Use the [readiness assessment](https://qorienta.com/assessment) to identify questions for your team. To [request an SDK pilot](https://qorienta.com/partnerships?project=sdk#proposal), describe the format, byte limit and outcome you want to test. Use synthetic data only.

## Proposed next steps

| Area | User benefit | How to check it |
| --- | --- | --- |
| SDK examples | Compare serializers across languages | Include Unicode escape cases in the public fixtures. |
| Lab accessibility | Run each demonstration without a pointing device | Complete a keyboard walkthrough with clear focus and labels. |
| Simulator | Compare more than two timelines | Preserve the same event order when comparing results. |
| Independent assessment | Evaluate public tools before production use | Publish the agreed review scope and findings only after an independent assessment. |

Send technical feedback to [developers@qorienta.com](mailto:developers@qorienta.com). Public project updates appear on the [engineering page](https://qorienta.com/engineering).
