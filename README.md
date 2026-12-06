# Target-Monitoring-Using-2D-Cross-Correlation
Hardware implementation of target detection and monitoring using 2D cross-correlation with Verilog HDL and ModelSim simulation.
# Target Monitoring Using 2D Cross-Correlation

## 📌 Project Overview

This project implements a hardware-based target detection system using **2D Cross-Correlation** with Verilog HDL.

The system identifies a predefined target pattern within an 8×8 input image using a 3×3 template. A sliding-window approach is used to scan the image, calculate correlation values and identify the position with the maximum correlation.

The design uses a matched filter architecture for correlation computation and maximum-value tracking for target localization.

## 🎯 Objectives

- Implement 2D cross-correlation using Verilog HDL.
- Design a matched filter for template matching.
- Perform image scanning using a sliding-window technique.
- Calculate correlation values at different image positions.
- Identify the maximum correlation value and corresponding target position.
- Verify the hardware functionality using ModelSim.

## ⚙️ Design Specifications

| Parameter | Specification |
|---|---|
| Input Image | 8 × 8 |
| Target Template | 3 × 3 |
| Image Pixels | 8-bit |
| Template Pixels | 8-bit |
| Correlation Output | 32-bit |
| Valid Scanning Positions | 36 |
| HDL | Verilog |
| Simulation Tool | ModelSim |

## 🏗️ System Architecture

The design consists of three major components:

1. **Input Image and Template:** Stores the 8×8 input image and 3×3 target template.
2. **Matched Filter:** Performs pixel-wise multiplication and accumulation to calculate correlation.
3. **Maximum Correlation Detection:** Compares correlation values and identifies the position with the highest value.

### Block Diagram

```text
       8×8 Input Image
              |
              v
       Sliding Window
          (3×3)
              |
              v
       3×3 Target Template
              |
              v
         Matched Filter
              |
              v
      2D Cross-Correlation
              |
              v
      Maximum Correlation
          Detection
              |
              v
       Target Position
              |
              v
         Final Output
```

## 🧮 Mathematical Formulation

The 2D cross-correlation operation is calculated as:

C(x,y) = Σ Σ I(x+i,y+j) × T(i,j)

where:

- I represents the input image.
- T represents the target template.
- C(x,y) represents the correlation value at a particular position.

The maximum correlation is determined by:

Cmax = max C(x,y)

The position corresponding to the maximum correlation is considered the detected target location.

## 🔄 Working Methodology

1. Initialize the 8×8 input image and 3×3 target template.
2. Extract a 3×3 window from the input image.
3. Pass the image-window pixels and template pixels to the matched filter.
4. Perform pixel-wise multiplication and accumulation.
5. Calculate the correlation value for the current position.
6. Compare the correlation value with the previously stored maximum.
7. Update the maximum correlation and target position when a higher value is obtained.
8. Repeat the process for all 36 valid scanning positions.

## 💻 Tools and Technologies

- Verilog HDL
- ModelSim – Functional Simulation
- Cadence Genus – RTL Synthesis

## 📂 Project Structure

```text
Target-Monitoring-Using-2D-Cross-Correlation/
│
├── README.md
│
├── RTL/
│   ├── matched_filter.v
│   └── target_detection.v
│
├── Testbench/
│   └── target_tb.v
│
└── Results/
    ├── ModelSim_Transcript.png
    ├── Final_Detection_Result.png
    └── Simulation_Waveform.png
```

## 📊 Simulation Results

The design was simulated using ModelSim.

The simulation successfully demonstrates:
- Sliding-window image scanning.
- Pixel-wise multiplication and accumulation.
- Correlation value generation.
- Maximum correlation tracking.
- Target position identification.

### Final Detection Result

| Parameter | Result |
|---|---:|
| Maximum Correlation | 5952 |
| Target Position (Linear Index) | 42 |
| Target Row | 5 |
| Target Column | 2 |
| Total Valid Positions | 36 |

The maximum correlation value of 5952 was obtained at linear scanning index 42.

### ModelSim Waveform

The waveform demonstrates the clock signal, image-window inputs, correlation output, scanning index and maximum correlation tracking.

### ModelSim Transcript

The transcript displays the correlation values calculated at different scanning positions and the final detected target position.

## 🚀 Applications

- Image Processing
- Template Matching
- Target Detection
- Digital Signal Processing
- Hardware-Accelerated Image Processing

## 👨‍💻 Author

**Palempalli Lakshmi Narasimha**

B.Tech – VLSI, VIT Chennai
