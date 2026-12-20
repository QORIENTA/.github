[![QORIENTA — Post-quantum cryptography](https://raw.githubusercontent.com/QORIENTA/.github/main/qorienta.svg)](https://qorienta.com/)

<p align="center">
  <a href="https://qorienta.com/developers"><strong>Developers</strong></a> &nbsp; · &nbsp;
  <a href="https://qorienta.com/research"><strong>Research</strong></a> &nbsp; · &nbsp;
  <a href="https://qorienta.com/lab"><strong>Interactive lab</strong></a> &nbsp; · &nbsp;
  <a href="https://qorienta.com/trust/disclosure"><strong>Security</strong></a>
</p>

### [ML-KEM sizing SDK](https://github.com/QORIENTA/QORIENTA)

Will a public key and ciphertext fit in a 3,072-byte JSON record? In our ML-KEM-768 example, encoding the raw key in Base64 leaves **8 bytes free**. Wrapping the key in SPKI before encoding puts the record **20 bytes over** the limit.

[Try the calculator](https://qorienta.com/developers#playground) · [Read the API guide](https://github.com/QORIENTA/QORIENTA/blob/main/docs/API.md) · [Run the Node.js example](https://github.com/QORIENTA/QORIENTA/blob/main/examples/compare.mjs)

### Explore the lab

- **[A 30-second key](https://qorienta.com/lab/expiry)** — Generate a key in your browser and test the same operation before and after it expires.
- **[Inside a quantum computer](https://qorienta.com/lab/quantum-computer)** — Take apart a 3D model and trace the signal path from the control lines to the qubit chip.

[Contact QORIENTA](https://qorienta.com/contact) · [Report a security issue privately](https://qorienta.com/trust/disclosure)
