# QRNG-1

A quantum random number generator that runs on real IBM Quantum hardware.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Qiskit](https://img.shields.io/badge/Qiskit-6929C4?style=flat-square&logo=qiskit&logoColor=white)
![License](https://img.shields.io/badge/license-Apache%202.0-6B7280?style=flat-square)

An 8-qubit circuit made as companion code for a research paper on quantum computing and random number generation.

## How it works

Real qubits have a slight bias toward `0` or `1` during initialization. The circuit applies X gates to the first four qubits and Hadamard gates to all eight, then measures the register:

- The X gates balance the initialization bias across the register.
- The Hadamard gates put each qubit into superposition.
- The measured 8-bit result is converted to an integer from 0 to 100.

<p align="center">
  <img width="620" alt="QRNG circuit architecture" src="https://github.com/user-attachments/assets/f9eb51ce-9c7e-4e0f-ad6d-58a006d1b4c2" />
</p>

## Files

| File | Purpose |
| --- | --- |
| `setup.py` | Saves your IBM Quantum API key locally |
| `main.py` | Runs the circuit on the least busy IBM Quantum backend |
| `simulator.py` | Runs the same circuit locally with Aer and plots the result distribution |

## Setup

Install the dependencies:

```sh
pip install qiskit qiskit-ibm-runtime qiskit-aer matplotlib
```

Create an API key on the [IBM Quantum Platform](https://quantum.ibm.com/), paste it into `setup.py`, then save it:

```sh
python setup.py
```

Do not commit your real API key.

## Usage

```sh
python main.py       # real IBM Quantum hardware
python simulator.py  # local Aer simulator
```

`simulator.py` uses `display()` for the circuit diagram and histogram, so run it in Jupyter or a notebook environment.

## Notes

- `main.py` requests a single shot (`shotNum = 1`), so one run consumes roughly 1–2 seconds of IBM Quantum runtime plus queue time. Generating many numbers in a batch is far more efficient than one at a time, since the runtime overhead barely grows.
- The raw 8-bit value is mapped to 0–100 with `round(value * 100 / 255)`.

## License

Apache License 2.0 — see [LICENSE](LICENSE).
