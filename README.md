\# CUDA Grayscale Image Processing



\*\*PGC Evaluation 2 – Parallel and GPU Computing\*\*



\## Project Overview



This project demonstrates GPU-based grayscale image processing using NVIDIA CUDA. It focuses on converting RGB images into grayscale images and examining CPU and GPU processing performance.



The original project was developed on another computer. As that computer is currently unavailable, the original source code, input/output images, and raw benchmark files could not be recovered. This repository preserves the available project screenshots as documentation and evidence.



\## Problem Statement



To study CUDA-based image processing and understand how GPU parallelism can be used for pixel-level operations such as RGB-to-grayscale conversion.



\*\*Related topic:\*\* 2D Convolution and Image Filtering. Grayscale conversion is a pixel-wise operation, not itself a 2D convolution.



\## Grayscale Conversion



A commonly used weighted formula for RGB-to-grayscale conversion is:



`Gray = 0.299R + 0.587G + 0.114B`



\## Project Objectives



\- Understand CUDA environment and compiler setup.

\- Study GPU-based image processing.

\- Understand CPU and GPU execution.

\- Examine performance comparison and benchmarking.

\- Observe repeated benchmark results.



\## Technologies



\- NVIDIA CUDA

\- C/C++ and CUDA C

\- Python

\- OpenCV and NumPy

\- NVIDIA GPU



\## Available Project Evidence



The `screenshots` folder contains 12 screenshots documenting the project setup, image-processing workflow, CUDA execution, CPU/GPU comparison, and performance analysis.



\## Repository Structure



```text

PGC-Eval-2-CUDA-Grayscale/

│

├── README.md

│

└── screenshots/

&#x20;   ├── 01-gpu-system-information.jpeg

&#x20;   ├── 02-cuda-compiler-setup.jpeg

&#x20;   ├── 03-project-directory-setup.jpeg

&#x20;   ├── 04-project-structure-creation.jpeg

&#x20;   ├── 05-python-environment-setup.jpeg

&#x20;   ├── 06-image-processing-pipeline.jpeg

&#x20;   ├── 07-cpu-gpu-benchmark.jpeg

&#x20;   ├── 08-image-input-validation.jpeg

&#x20;   ├── 09-cuda-grayscale-execution.jpeg

&#x20;   ├── 10-cpu-gpu-comparison.jpeg

&#x20;   ├── 11-performance-analysis.jpeg

&#x20;   └── 12-five-run-benchmark-results.jpeg

```



\## Screenshots



\### Environment and Setup



!\[GPU System Information](screenshots/01-gpu-system-information.jpeg)



!\[CUDA Compiler Setup](screenshots/02-cuda-compiler-setup.jpeg)



!\[Project Directory Setup](screenshots/03-project-directory-setup.jpeg)



!\[Project Structure](screenshots/04-project-structure-creation.jpeg)



!\[Python Environment](screenshots/05-python-environment-setup.jpeg)



\### Image Processing and Execution



!\[Image Processing Pipeline](screenshots/06-image-processing-pipeline.jpeg)



!\[CPU GPU Benchmark](screenshots/07-cpu-gpu-benchmark.jpeg)



!\[Image Input Validation](screenshots/08-image-input-validation.jpeg)



!\[CUDA Grayscale Execution](screenshots/09-cuda-grayscale-execution.jpeg)



\### Performance Analysis



!\[CPU GPU Comparison](screenshots/10-cpu-gpu-comparison.jpeg)



!\[Performance Analysis](screenshots/11-performance-analysis.jpeg)



!\[Five Run Benchmark Results](screenshots/12-five-run-benchmark-results.jpeg)



\## Conclusion



This repository documents a CUDA grayscale image-processing project through the available screenshots. The screenshots provide evidence of the development environment, execution workflow, and performance evaluation.



\*\*Author:\*\* Sandesh Tonni

