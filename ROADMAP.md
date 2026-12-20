# Engineering roadmap

This roadmap describes priorities for public tools. Future items are proposals with no committed release dates.

## Available for evaluation

- [ML-KEM sizing SDK](https://github.com/QORIENTA/QORIENTA) compares two JSON formats against a byte budget. The offline calculator reproduces the byte counts.
- [Quantum Lab](https://qorienta.com/lab) includes browser experiments with temporary keys.
- [Inside a quantum computer](https://qorienta.com/lab/quantum-computer) demonstrates a superconducting system as an interactive 3D cutaway.
- [SatoshiQuantum simulator](https://qorienta.com/lab/simulator) illustrates how an approval quorum interacts with expiry.

- [Quantum Security Toolkit](https://qorienta.com/toolkit) combines migration priorities, raw byte limits and approval timing in a local report.
- [Record size benchmarks](https://github.com/QORIENTA/quantum-security-benchmarks) compare six JSON records with and without a version field.
- [SDK v1.1.0](https://github.com/QORIENTA/QORIENTA/releases/tag/v1.1.0) measures added fields locally and includes Python and Go examples. The simulator now compares policies using the same timeline.

## Proposed next steps

| Area | User benefit | How to check it |
| --- | --- | --- |
| SDK examples | Compare serializers across languages | Include Unicode escape cases in the public fixtures. |
| Lab accessibility | Run each demonstration without a pointing device | Complete a keyboard walkthrough with clear focus and labels. |
| Simulator | Compare more than two timelines | Preserve the same event order when comparing results. |
| Independent assessment | Evaluate public tools before production use | Publish the agreed review scope and findings only after an independent assessment. |

Send technical feedback to [developers@qorienta.com](mailto:developers@qorienta.com). Public project updates appear on the [engineering page](https://qorienta.com/engineering).
