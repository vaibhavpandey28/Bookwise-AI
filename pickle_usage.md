# Pickle (.pkl) Usage Explanation

Pickle is Python's built‑in binary serialization format. It can convert most Python objects (lists, dicts, pandas DataFrames, NumPy arrays, custom classes, etc.) into a byte stream that can be saved to disk and later restored with `pickle.load`.  

**Pros**
- Preserves Python object structure, types, and nested data.
- Works out‑of‑the‑box for many common data structures.

**Cons / Security Risks**
- Unpickling data from an untrusted source can execute arbitrary code, making it a **security vulnerability**.  
- Files are not human‑readable.
- Not portable to other languages.

In this project we store pre‑processed data (e.g., trained models, pre‑computed feature matrices) as `.pkl` files.  Below is a utility script that walks the repository, attempts to load every `.pkl` file, and prints a short summary of the loaded object (type, shape for DataFrames/ndarrays, etc.).  Errors are caught and reported so you can quickly identify corrupted or incompatible pickle files.

---

```python
# test_pickle.py
"""Utility to discover and inspect all .pkl files in the repository.

Run with:
    python test_pickle.py
"""
import os
import pickle
import pandas as pd
import numpy as np

def summarize(obj):
    """Return a short description of *obj* for common types."""
    if isinstance(obj, pd.DataFrame):
        return f"DataFrame shape={obj.shape}, columns={list(obj.columns)}"
    if isinstance(obj, np.ndarray):
        return f"ndarray shape={obj.shape}, dtype={obj.dtype}"
    return f"{type(obj)}"

def main():
    root_dir = "."  # Adjust if you want a specific subdirectory
    for dirpath, _, filenames in os.walk(root_dir):
        for filename in filenames:
            if filename.lower().endswith('.pkl'):
                path = os.path.join(dirpath, filename)
                try:
                    with open(path, 'rb') as f:
                        obj = pickle.load(f)
                    print(f"[OK]   {path}: {summarize(obj)}")
                except Exception as e:
                    print(f"[FAIL] {path}: {e}")

if __name__ == "__main__":
    main()
```

**How to use**
1. Save this file as `test_pickle.py` in the project root (or any subfolder).
2. From the terminal run `python test_pickle.py`.
3. The script will list each `.pkl` file it finds and either:
   - `[OK]` with a concise description of the loaded object, or
   - `[FAIL]` with the exception that occurred during unpickling.

This helps verify that all pickle files are valid and gives you quick insight into their contents.
