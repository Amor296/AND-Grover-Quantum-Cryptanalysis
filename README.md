# Quantum Key Recovery on a Toy AND Cipher via Grover's Algorithm

**Project Type:** Quantum Cryptanalysis | **Language:** Python | **Framework:** Qiskit | **Algorithm:** Grover's Search

---

## 🎓 Educational Project Disclaimer

This repository is an educational project designed to demonstrate the fundamental principles of Grover's Quantum Search Algorithm and its application to a simplified key-recovery problem.

The 4-bit AND-based cipher used in this experiment is an intentionally simplified toy model. It allows the quantum circuit, oracle construction, phase kickback, uncomputation, and diffusion operator to be studied step by step.

**This project is not intended to attack real-world cryptographic algorithms or systems**, such as AES.

## 🔍 Project Overview

An end-to-end educational quantum cryptanalysis experiment implementing a Known-Plaintext Attack (KPA) on a 4-bit toy AND cipher using Grover's Quantum Search Algorithm.

The experiment demonstrates:

- Construction of a quantum key-search circuit.
- Evaluation of candidate keys using a bitwise AND operation.
- Oracle-based marking of the correct key.
- Amplitude amplification using Grover's diffuser.
- Ideal quantum simulation using Qiskit AerSimulator.
- Experimental execution on IBM Quantum physical hardware.
- Comparison between ideal simulation and real quantum hardware results.

## 🔬 Problem Formulation & Cryptographic Model

In this simplified model, the ciphertext is generated using a bitwise AND operation between the plaintext and the secret key:

\[
C=P\land K
\]

Given:

| Parameter | Value |
|---|---|
| Plaintext \(P\) | `1111` |
| Target Ciphertext \(C\) | `1010` |
| Key Size | 4 bits |
| Key Space \(N\) | \(2^4=16\) |
| Expected Key \(K\) | `1010` |

The objective is to find the unique candidate key satisfying:

\[
P\land K=C
\]

Substituting the known values:

\[
1111\land K=1010
\]

Therefore, the expected key is:

\[
\boxed{K=1010}
\]

The expected key is used only for verification and is not provided to the quantum search circuit.

## ⚛️ Quantum Circuit Architecture

The complete quantum circuit uses **13 qubits and 4 classical bits**.

### Quantum Register Allocation

| Register | Qubits | Role |
|---|---|---|
| Plaintext | \(q[0..3]\) | Stores the known plaintext `1111` |
| Key Register | \(q[4..7]\) | Represents the 16 candidate keys |
| Output Register | \(q[8..11]\) | Stores the result of the AND evaluation |
| Ancilla | \(q[12]\) | Enables phase kickback |
| Classical Register | \(c[0..3]\) | Stores the measured key bits |

### Circuit Workflow

**Plaintext Initialization**

The plaintext register is initialized to:

\[
|P\rangle=|1111\rangle
\]

**Key Superposition**

Hadamard gates are applied to the four key qubits, creating an equal superposition over all 16 candidate keys:

\[
|\psi\rangle=\frac{1}{\sqrt{16}}\sum_{k=0}^{15}|k\rangle
\]

**AND Evaluation**

The circuit evaluates the bitwise AND operation between the plaintext and each candidate key:

\[
C'=P\land k
\]

**Oracle and Phase Kickback**

The oracle compares the computed output against the target ciphertext and marks the correct key by changing its phase.

**Uncomputation**

The temporary output register is restored to its initial state, preventing unwanted entanglement with the key register.

**Grover Diffuser**

The diffuser amplifies the probability amplitude of the marked key.

**Measurement**

The key register is measured after three Grover iterations.

## 📐 Grover Search: Theoretical Calculations

The search space contains:

\[
N=2^4=16
\]

There is one expected solution:

\[
M=1
\]

The approximate optimal number of Grover iterations is:

\[
R\approx\left\lfloor\frac{\pi}{4}\sqrt{\frac{N}{M}}\right\rceil
\]

\[
R\approx\left\lfloor\frac{\pi}{4}\sqrt{16}\right\rceil
\]

\[
\boxed{R=3}
\]

The initial probability amplitude angle is:

\[
\sin(\theta)=\sqrt{\frac{M}{N}}=\frac{1}{4}
\]

After three Grover iterations:

\[
\theta_3=(2R+1)\theta=7\theta
\]

The theoretical success probability is:

\[
P_{\text{success}}=\sin^2(7\theta)
\]

\[
\boxed{P_{\text{success}}\approx96.13\%}
\]

This is the expected ideal success probability for one marked solution in a 16-element search space.

## 📊 Experimental Results & Hardware Analysis

The experiment was evaluated using 1024 measurement shots on both the ideal simulator and IBM Quantum physical hardware.

### Simulation vs. Hardware

| Metric | AerSimulator | IBM Quantum Hardware |
|---|---:|---:|
| Number of shots | 1024 | 1024 |
| Correct key measurements | 986 | 93 |
| Empirical success rate | 96.29% | 9.08% |
| Theoretical success rate | 96.13% | 96.13% |
| Grover iterations | 3 | 3 |

**Measurement bit ordering:** The logical key is `1010`. Due to Qiskit's classical bit-string display convention, the corresponding measured bitstring appears as `0101` in the results.

### Ideal Simulation Results

The AerSimulator achieved:

\[
\frac{986}{1024}\times100\approx96.29\%
\]

This result is close to the theoretical Grover success probability of approximately 96.13%.

### Physical Hardware Results

The physical quantum hardware achieved:

\[
\frac{93}{1024}\times100\approx9.08\%
\]

The uniform random baseline for a 16-element search space is:

\[
P_{\text{random}}=\frac{1}{16}=6.25\%
\]

This means the observed hardware success rate was above the uniform random baseline. However, this difference alone does not establish a statistically conclusive quantum advantage.

### NISQ Hardware Limitations

Real quantum processors are affected by several physical limitations:

- **Gate Errors:** Imperfect quantum gates introduce errors during circuit execution.
- **Decoherence:** Quantum states lose their coherence over time.
- **Circuit Depth:** Deep circuits are more vulnerable to accumulated noise.
- **Two-Qubit Gate Overhead:** Multi-qubit operations and hardware connectivity constraints can increase the number of physical gates required.

The transpiled hardware circuit had the following reported characteristics:

| Metric | Value |
|---|---:|
| Circuit Depth | 1291 |
| Total Operations | 2775 |
| CZ Gates | 636 |
| SX Gates | 1236 |
| RZ Gates | 886 |

These hardware characteristics help explain why the physical results differ substantially from the ideal simulation.

## 📂 Repository Structure

```text
AND-Grover-Quantum-Cryptanalysis/
│
├── notebooks/
│   └── AXR.ipynb
│
├── images/
│   ├── grover_circuit.png
│   ├── simulator_histogram.png
│   ├── hardware_circuit.png
│   └── hardware_histogram.png
│
├── results/
│   ├── simulator_counts.json
│   ├── hardware_counts.json
│   └── grover_And_circuit.qpy
│
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

## 📋 Files & Directory Breakdown

| Item | Description |
|---|---|
| `notebooks/AXR.ipynb` | Complete experiment implementation and analysis |
| `images/` | Circuit diagrams and measurement histograms |
| `simulator_counts.json` | Raw measurement counts from ideal simulation |
| `hardware_counts.json` | Raw measurement counts from physical hardware |
| `grover_And_circuit.qpy` | Serialized Qiskit quantum circuit |
| `requirements.txt` | Required Python dependencies |
| `LICENSE` | Project license |

## 🚀 Getting Started

### Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/AND-Grover-Quantum-Cryptanalysis.git

cd AND-Grover-Quantum-Cryptanalysis
```

Replace `YOUR_USERNAME` with the actual GitHub username.

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Notebook

Open the notebook using JupyterLab:

```bash
jupyter lab notebooks/AXR.ipynb
```

You can also upload the notebook to Google Colab and execute its cells sequentially.

### IBM Quantum Hardware Execution

To execute the experiment on IBM Quantum hardware, an IBM Quantum account and API token are required.

For Google Colab, configure the following secrets:

- `IBM_QUANTUM_TOKEN`
- `IBM_QUANTUM_INSTANCE`

**Important:** Never upload API tokens, credentials, or private account information to the repository.

## 🎯 Key Learning Outcomes

This experiment demonstrates:

- How Grover's Algorithm searches an unstructured key space.
- How a quantum oracle marks a correct candidate key.
- Why uncomputation is necessary in reversible quantum circuits.
- How phase kickback enables oracle-based phase marking.
- How the diffuser amplifies the probability of the correct key.
- Why ideal simulation results differ from physical quantum hardware results.
- How NISQ limitations affect practical quantum algorithm execution.

## 📜 License

This project is intended to be distributed under the MIT License.

## 👤 Author

**Amr Alaa**

