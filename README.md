![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![AI Model](https://img.shields.io/badge/AI-Llama--3.3-purple?style=for-the-badge&logo=openai&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

An optimized, thread-safe, and non-blocking concurrent queue implementation designed for high-thorughput systems. This personal project of mine are built so i could explore low-level systems programming, focusing on Atomic Operations and Memory Ordering to eliminate the overhead associated with trasitional mutex locks.

## 🚀 R&D Objectives

This project was developed as a personal deep-dive into systems engineering, focusing on:

- Ensuring that multiple threads (Producers/Consumers) can progress without being blocked by others.
- Minimizing cache misses and avoiding false sharing using proper memory alignment.
- Utilizing `std:atomic` and `std:memory_order` for precise consistency control.

## 🛠 Technical Highlights

- This project implemented the core logic using `std:atomic_compare_exchange_weak` for efficient head/tail pointer updates.
- Designed to handle the "ABA Problem" and ensure safe object reclamation in a concurrent environment.
- Scalability analysis across multiple CPU cores to comapre throughput against `std:mutex` based implementations.
- Verified zero memory leaks and race conditions using Valgrind and Helgrind

## 💻 Environment & Setup

- **Language:** C++17.
- **OS:** Developed and tested on WSL2 (Ubuntu 22.04 LTS).
- **Build System:** CMake 3.10+.

## How to Build

```mkdir build && cd build
cmake ..
make
./LockFreeQueue

```

**Developed by:** Samuel Franciscus Togar Hasurungan
