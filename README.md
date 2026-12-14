# AutoGuard
### Vehicle Intelligence & Risk Analysis System

## Project Overview
AutoGuard is a Python-based application designed to help vehicle owners and prospective buyers make informed financial decisions by analyzing vehicle specifications, ownership expenses, and financial risk.

## Key Features
- **VIN Decoder:** Retrieves vehicle specifications using the NHTSA API.
- **Ownership Cost Calculator:** Calculates monthly and annual ownership costs using loan amortization, insurance, fuel, and maintenance expenses.
- **Maintenance Tracker:** Records and tracks vehicle maintenance expenses.
- **Financial Risk Assessment:** Evaluates vehicle affordability using rule-based risk classification.
- **Persistent Data Storage:** Saves vehicle search history and maintenance records locally using JSON.
- **Input Validation and Error Handling:** Handles invalid inputs, API failures, and file operations.

## Technologies Used
- Python
- NHTSA REST API
- Requests
- JSON
- Git and GitHub

## Getting Started
Install the required dependency:
```bash
pip install requests
```
Run the application:
```bash
python AutoGuard.py
```

## Privacy
Vehicle search history and maintenance records are stored locally and excluded from this repository.

## Project Background
Developed as part of Application Development I at Kennesaw State University in Fall 2026. Inspired by personal experiences with vehicle ownership and unexpected maintenance expenses.

## Author
Jarod Thomas

Information Systems | Kennesaw State University

[LinkedIn](https://www.linkedin.com/in/jarod-thomas)
