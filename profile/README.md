[![QORIENTA — Post-quantum cryptography](https://raw.githubusercontent.com/QORIENTA/.github/main/qorienta.svg)](https://qorienta.com/)

<p align="center">
  <a href="https://qorienta.com/developers"><strong>Developers</strong></a> &nbsp; · &nbsp;
  <a href="https://qorienta.com/research"><strong>Research</strong></a> &nbsp; · &nbsp;
  <a href="https://qorienta.com/lab"><strong>Interactive lab</strong></a>
</p>

## About QORIENTA

QORIENTA is an independent research lab. We study how post-quantum cryptography changes data formats and how key lifetimes affect access to protected data.

### Developer tools

[**ML-KEM sizing SDK**](https://github.com/QORIENTA/QORIENTA) · [Download v1.0.0](https://github.com/QORIENTA/QORIENTA/releases/tag/v1.0.0) · [API guide](https://github.com/QORIENTA/QORIENTA/blob/main/docs/API.md) · [Test results](https://github.com/QORIENTA/QORIENTA/actions/workflows/ci.yml)

Will a public key and ciphertext fit in 3,072 bytes? In our ML-KEM-768 JSON example, the raw format leaves **8 bytes free**. Wrapping the key in SPKI before Base64 encoding puts the record **20 bytes over** the limit. [Try the calculator](https://qorienta.com/developers#playground).

### Featured projects

[![Browser lab key timer, 3D cryostat cutaway and three simulated approvals](https://raw.githubusercontent.com/QORIENTA/.github/main/lab-previews.png)](https://qorienta.com/lab)

- **[Quantum Lab](https://github.com/QORIENTA/quantum-lab)** · [Try the lab](https://qorienta.com/lab/expiry)  
  Test a key before and after expiry. Inspect random bytes in your browser.
- **[Quantum computer in 3D](https://github.com/QORIENTA/quantum-computer-3d)** · [Explore the model](https://qorienta.com/lab/quantum-computer)  
  Isolate 12 components and trace the signal path to the qubit chip.
- **[SatoshiQuantum](https://github.com/QORIENTA/satoshiquantum-simulator)** · [Run the simulator](https://qorienta.com/lab/simulator)  
  Simulate a three-of-five approval decision against a deadline.

### Research and engineering

[Research library](https://qorienta.com/research) · [Engineering roadmap](https://github.com/QORIENTA/.github/blob/main/ROADMAP.md) · [Contributing](https://github.com/QORIENTA/.github/blob/main/CONTRIBUTING.md) · [Support](https://github.com/QORIENTA/.github/blob/main/SUPPORT.md)

### Security and disclosure

[Report security concerns privately](https://qorienta.com/trust/disclosure). Use synthetic examples in public discussions and keep real credentials and personal information out of issues.
