# Experimental Verification of Bipartite E91 and Tripartite GHZ Protocols

Implementation and experimental comparison of the bipartite **E91** (CHSH inequality) and tripartite **GHZ** (Mermin inequality) quantum key distribution protocols using **Qiskit** and **IBM Quantum** hardware (`ibm_fez`), with and without a simulated intercept-resend eavesdropper (Eve).

📄 **Full Paper:** [Read `E91_GHZ_Protocols.pdf`](./E91_GHZ_Protocols.pdf)

---

## Repository Structure

```text
E91-GHZ-IBM-Quantum/
├── README.md
├── E91_GHZ_Protocols.pdf              # Full project paper (PDF)
├── LICENSE                            # MIT License
└── simulation/
    ├── Quantum_E91_GHZ.ipynb          # Main Qiskit simulation & analysis notebook
    ├── ibm_results.json               # Saved execution results from IBM Quantum (ibm_fez)
    ├── both_circuits.pdf              # Generated E91 & GHZ quantum circuits
    └── e91_vs_ghz_comparison.pdf      # Comparison plots (Local, IBM, Local + Eve)
```

---

## Key Results

Both protocols were executed using `SamplerV2` ($N = 4000$ shots per setting) on the noiseless local simulator (`AerSimulator`) and on IBM Quantum hardware (`ibm_fez`).

| Quantity | Theory | Local (Noiseless) | IBM (`ibm_fez`) | Local + Eve ($Z$-basis) |
| :--- | :---: | :---: | :---: | :---: |
| **CHSH ($S$)** | $2\sqrt{2} \approx 2.83$ | $2.81 \pm 0.02$ | $2.58 \pm 0.02$ | $1.43 \pm 0.03$ |
| **QBER (key)** | $0.0\%$ | $0.0\%$ | $4.7\%$ | $38.2\%$ |
| **Mermin ($M$)** | $4.00$ | $4.00 \pm 0.00$ | $3.49 \pm 0.02$ | $-0.03 \pm 0.03$ |

- **Real Hardware (`ibm_fez`):** Both E91 ($S = 2.58 > 2$) and GHZ ($M = 3.49 > 2$) violate their classical bounds despite gate and readout noise.
- **Eavesdropping Attack (Eve):** A $Z$-basis intercept-resend attack collapses entanglement, dropping both $S$ and $M$ below the classical limit ($2$) and raising the QBER to $38.2\%$, making the attack detectable.

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/ABDELLAHAZAROUAL/E91-GHZ-IBM-Quantum.git
   cd E91-GHZ-IBM-Quantum/simulation
   ```
2. Open and run `Quantum_E91_GHZ.ipynb` in Jupyter Notebook or VS Code (make sure `ibm_results.json` stays in the same `simulation/` folder).
3. Required Python packages: `qiskit`, `qiskit-aer`, `matplotlib`, `numpy`.

---

## Authors

- **Abdellah Azaroual**
- **Kaltouma Khiyach**

*Master in Matter and Radiation — ESMaR, Faculty of Sciences, Mohammed V University in Rabat, Morocco.*

## License

This project is licensed under the MIT License — see the [LICENSE](./LICENSE) file for details.
