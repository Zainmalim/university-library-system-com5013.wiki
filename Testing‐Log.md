## Automated Test Suite Results (`test_library.py`)
All unit, boundary, and stress tests were executed via `python test_library.py`.

| Test Case | Purpose | Expected Result | Actual Result | Status |
| :--- | :--- | :--- | :--- | :--- |
| **1. Empty Library** | Lookup, delete, sort, borrow, and return on an empty structure | Graceful `None`/`False`/`[]` or "not found" message without crashes | Handled cleanly without exceptions | PASS |
| **2. Zero & Null Values** | Store book with `year=0`, `copies=0`, empty strings, and search `None` | Zero-copy borrow enters waitlist; `None` lookup returns `None` | Handled cleanly | PASS |
| **3. >64-bit ISBN** | Insert and retrieve a 128-bit+ integer ISBN | Exact match returned without integer overflow | Exact match returned | PASS |
| **4. Borrow, Return & Waitlist** | Test FIFO reservation ordering when copies reach 0 | First queued user (`u2`) is notified on return | `u2` notified first | PASS |
| **5. Merge Sort** | Sort records by `title` and `year` | Alphabetical and chronological ordering | Verified exact order | PASS |
| **6. 1,000,000 Items** | Stress test HashTable insertion and lookup at scale | Fast $O(1)$ average-case retrieval | 1,000,000 items inserted in 4.73s; lookup in 0.0075ms | PASS |
