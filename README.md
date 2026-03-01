# Performance Testing with Pytest

## Overview
This project demonstrates an automated performance benchmarking approach using `pytest`.  
It measures execution time of a simulated analysis workflow to help detect performance regressions.

---

## Features
- **High-Precision Timing:** Uses `time.perf_counter()` for accurate execution time measurement.
- **Structured Metadata:** Includes test metadata for organized reporting.
- **Regression Detection Ready:** Designed to identify performance degradation over time.

---

## Requirements
- Python 3.8+
- pytest

Install dependencies:

```bash
pip install pytest
pytest -s performance_test.py
