# ML for Quantum State Tomography (QST)

This repository contains the consolidated work for the Quantum Computing Open Project covering Assignments 1–5.  
The focus is machine learning approaches for quantum state reconstruction, quantum channel classification, and quantum algorithm exploration.

Assignment 2 was completed separately and its repository link is included in this repository.

---

## Project Overview

Quantum State Tomography (QST) reconstructs quantum states from measurement data.  
This project explores machine learning approaches for:

- Quantum state reconstruction  
- Physical constraint enforcement (Hermitian, PSD, unit trace)  
- Quantum channel classification  
- HHL quantum algorithm exploration  
- Performance and scalability analysis  

---

## Repository Structure

## Repository Structure

**ML-FOR-QST**

- **notebooks/**
  - Assignment1.ipynb
  - Assignment3.ipynb
  - Assignment4.ipynb
  - Assignment5.ipynb

- **models/**
  - model_track2_2qubits.pkl
  - channel_classifier.joblib

- **results/**
  - scalability_results.csv

- **data/**
- **src/**
- assignment2_repo_link.txt


## Assignments Summary

### Assignment 1
Introduction to quantum states, tomography fundamentals, dataset preparation, and baseline ML exploration.

### Assignment 2 (Separate Repository)
Neural-network-based Quantum State Tomography using a quantized MLP architecture with Cholesky parameterization to ensure physically valid density matrices.

### Assignment 3
Quantum channel classification using features extracted from Kraus operators, followed by model training and evaluation.

### Assignment 4
Integration of trained models, compatibility testing, and evaluation pipeline validation.

### Assignment 5
Study and simulation of the HHL quantum algorithm with scalability and performance analysis.

---

## Key Results

- High-fidelity quantum state reconstruction (>0.99)  
- Efficient quantum channel classification performance  
- Stable model evaluation pipeline  
- Documented scalability analysis  

---

## Requirements

Typical dependencies:

- Python 3.9+
- NumPy
- Scikit-learn
- PyTorch (Assignment 2)
- Qiskit
- Pandas
- Matplotlib

---

## Future Scope

- Scaling tomography to higher qubit systems  
- Hardware implementation exploration  
- Improved hybrid quantum-classical models  
- Noise-resilient reconstruction methods  

---

## Author

Darabala Sohan Mahendra  
B.Tech Computer Science  
IIT Roorkee  
Quantum Computing Open Project
