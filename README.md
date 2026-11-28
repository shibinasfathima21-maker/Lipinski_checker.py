# Lipinski Rule Checker

Checks if a molecule can be a drug using Lipinski's Rule of Five.

Rules:
- MolWt < 500
- LogP < 5
- H-Donors < 5
- H-Acceptors < 10

Tested: Ethanol, Aspirin, Paracetamol - All Pass
Built with RDKit in Python.
