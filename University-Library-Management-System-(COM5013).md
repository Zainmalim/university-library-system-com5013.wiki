
## Project Overview
This repository contains the design, implementation, and testing of an object-oriented **University Library Management System** built in **Python** for **COM5013 Algorithms and Data Structures**. The application allows users to catalogue, search, borrow, return, and sort university books, journals, and media items efficiently.

## Planned Architecture & Data Structures
* **Book & Media Storage (ISBN Lookup):** Custom **Hash Table with Separate Chaining** — provides $O(1)$ average-case insertion, deletion, and lookup while handling collisions cleanly as the catalogue grows.
* **Catalogue Sorting:** **Merge Sort** — guarantees $O(n \log n)$ time complexity across best, average, and worst cases for sorting records by title, author, year, or ISBN.
* **Loan & Reservation Queue:** **FIFO Queue (`collections.deque`)** — manages book waitlists with $O(1)$ enqueue and dequeue operations.

## Development & Tracking
* **Issues:** Used to plan and track each implementation milestone and bug fix.
* **Commit History:** Reflects iterative, modular development following Python (`snake_case`) coding standards.
* **Testing Log:** See the `Testing-Log` wiki page for unit tests and edge-case results (empty structures, null/zero values, 1,000,000 items, and >64-bit IDs).