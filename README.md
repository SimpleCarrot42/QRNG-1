<div align="center">

# ⚛️ QRNG-1

**A quantum random number generator running on real IBM Quantum hardware.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Qiskit](https://img.shields.io/badge/Qiskit-6929C4?style=for-the-badge&logo=qiskit&logoColor=white)
![IBM Quantum](https://img.shields.io/badge/IBM%20Quantum-052FAD?style=for-the-badge&logo=ibm&logoColor=white)
![License](https://img.shields.io/badge/License-Apache%202.0-D22128?style=for-the-badge&logo=apache&logoColor=white)

</div>

An 8-qubit circuit built for IBM Quantum hardware, made as companion code for a research paper on quantum computing and random number generation.

## 🧠 How it works

Real qubits have a slight bias toward `0` or `1` during initialization. The circuit applies X gates to the first four qubits and Hadamard gates to all eight, then measures the register:

- The X gates balance the initialization bias across the register.
- The Hadamard gates put each qubit into superposition.
- The measured 8-bit result is converted to an integer from 0 to 100.

<p align="center">
  <img width="692" height="625" alt="QRNG circuit architecture" src="https://github.com/user-attachments/assets/f9eb51ce-9c7e-4e0f-ad6d-58a006d1b4c2" />
</p>

## 📁 Files

| File | Purpose |
| --- | --- |
| `setup.py` | Saves your IBM Quantum API key locally |
| `main.py` | Runs the circuit on the least busy IBM Quantum backend |
| `simulator.py` | Runs the same circuit locally with Aer and plots the result distribution |

## 🚀 Getting started

### 1. Install dependencies

```sh
pip install qiskit qiskit-ibm-runtime qiskit-aer matplotlib
```

### 2. Configure your IBM Quantum account

Create an API key on the [IBM Quantum Platform](https://quantum.ibm.com/), paste it into `setup.py`, then run:

```sh
python setup.py
```

Do not commit your real API key.

### 3. Run it

```sh
python main.py       # real IBM Quantum hardware
python simulator.py  # local Aer simulator
```

`simulator.py` uses `display()` for the circuit diagram and histogram, so run it in Jupyter or a notebook environment.

## 📝 Notes

- `main.py` requests a single shot (`shotNum = 1`), so one run consumes roughly 1–2 seconds of IBM Quantum runtime plus queue time. Generating many numbers in a batch is far more efficient than one at a time, since the runtime overhead barely grows.
- The raw 8-bit value is mapped to 0–100 with `round(value * 100 / 255)`.

## 📄 License

Apache License 2.0 — see [LICENSE](LICENSE).
