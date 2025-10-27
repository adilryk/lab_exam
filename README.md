# lab_exam
🧠 Parallel & Distributed Image Processing (PDC Mid exam)

This project demonstrates sequential, parallel, and distributed image processing using Python.
Each image is resized and watermarked using CPU-based multiprocessing for performance comparison.

📂 Project Structure
pdc_mid/
│
├── images_dataset/              # Input image dataset (subfolders allowed)
├── output_sequential/           # Output from sequential processing
├── output_parallel/             # Output from parallel processing
├── output_distributed/          # Output from distributed processing
│
├── sequential_process.py        # Task 1: Sequential image processing
├── parallel_process.py          # Task 2: Parallel image processing using multiprocessing.Pool
├── distributed_process.py       # Task 3: Simulated distributed processing using multiple nodes
│
├── report.pdf                   # Task 4: Final Report (Comparison + Discussion)
└── README.md                    # GitHub documentation file

⚙️ System Requirements

Python 3.8 or later

Pillow (pip install pillow)

Multiprocessing (built into Python)

Works on Windows, Mac, or Linux (CPU-based only)

🧩 Tasks Overview
🧱 Task 1 — Sequential Processing

Processes all images one by one using a single CPU core.

Output Example:

Sequential Processing Time: 0.54 seconds

⚡ Task 2 — Parallel Processing

Processes images using multiple CPU cores via multiprocessing.Pool.

Uses:

os.cpu_count() to detect available cores

time.perf_counter() for accurate timing

Results Example:

Workers	Time (s)	Speedup
1	0.75	1.00x
2	0.51	1.49x
4	0.51	1.49x
8	0.62	1.21x
🌐 Task 3 — Distributed Processing

Simulates multiple nodes (e.g., Node 1 and Node 2) working on different image batches.

Results Example:

Node 1 processed 47 images in 0.29s
Node 2 processed 47 images in 0.30s
Total distributed time: 0.53s
Efficiency: 34.23x over sequential

📊 Task 4 — Report

A short report (report.pdf) comparing all three approaches:

Method	Time (s)	Speedup
Sequential	0.54	1.00x
Parallel (4 workers)	0.51	1.49x
Distributed (2 nodes)	0.53	34.23x

Best Configuration:
✅ 4 workers gave optimal speedup due to balanced CPU utilization without overhead.

Discussion:
Parallelism significantly reduced processing time by utilizing multiple CPU cores. However, performance gains plateau after a certain number of workers due to I/O bottlenecks, data transfer overhead, and Python’s multiprocessing setup costs. Distributed processing further improved efficiency by splitting work across simulated nodes, showing how parallel computing scales in real-world systems.

🚀 How to Run

Place all input images inside images_dataset/ (can contain subfolders).

Run each script:

python sequential_process.py
python parallel_process.py
python distributed_process.py


Check outputs inside their respective folders.

🧑‍💻 Author

Adil Shafique
Department of Computer Science
Parallel & Distributed Computing – Midterm exam
