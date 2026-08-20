# FootfallCam – Graduate AI Engineer Assessment

**Candidate:** Wong Shen Hui  
**Position:** Graduate AI Engineer  
**Submission Date:** August 2026

---

## 1. Task Overview

Given a sample surveillance video (`sample.mp4`), the goal is to:

1. Identify which frames contain a staff member  
2. Locate the staff’s (x, y) coordinates when present

**Staff definition:** A person wearing the company name-tag logo.

---

## 2. Solution Approach

A two-stage pipeline was used:

1. **Person Detection**  
   YOLOv8m is used to detect all people in the frame (class 0).

2. **Staff Verification**  
   For every detected person, the upper torso region is cropped and searched using multi-scale + multi-orientation template matching against real logo samples extracted from the video.

### Key Techniques Used

- Multi-orientation templates (0°, 90°, 180°, 270°)
- Multi-scale template matching
- Torso-only search region (reduces false positives)
- CLAHE + Gaussian blur preprocessing for better robustness under different lighting

Three detection variants were implemented:

| Version | Description |
|---------|-------------|
| **Single Staff (Highest Score)** | Only the person with the highest matching score is marked as staff in each frame |
| **Single Staff + Sticky Tracking** | Once a staff is confirmed, the system continues tracking the same person using IoU + score margin (more stable trajectory) |
| **Multiple Staff** | All persons above the matching threshold are marked as staff (extra version for completeness) |

---

## 3. Results

### Output Files

- Annotated videos (blue box = person, green box = staff)
- CSV files containing: `frame`, `timestamp_sec`, `x`, `y`, `score`
- Trajectory plots and heatmaps (first 15 seconds removed to reduce noise)

### Visualizations

Trajectory and heatmap visualizations are available in the `results/` folder.

---

## 4. How to Run

1. Open the notebook: `notebook/AI_Evaluation_Test.ipynb`
2. Upload `sample.mp4` and the logo templates (`gg1.png`, `gg2.png`, `gg3.png`)
3. Run the cells in order
4. Results (videos, CSVs, visualizations) will be generated automatically

**Requirements:**

- Google Colab (recommended) or local environment with:
  - `ultralytics`
  - `opencv-python`
  - `pandas`
  - `matplotlib`
  - `scipy`

---

## 5. Repository Structure
FootfallCam-AI-Assessment-WongShenHui/
│
├── README.md
├── documentation/
│   └── Staff_Detection_Solution.pdf      # Official 1-2 page documentation
├── notebook/
│   └── AI_Evaluation_Test.ipynb          # Final Colab notebook
├── results/
│   ├── result_staff_detection_sticky.mp4 # Best version (recommended)
│   ├── staff_detections_sticky.csv
│   ├── trajectory_sticky.png
│   └── heatmap_sticky.png
└── extras/                               # Optional extra versions
├── result_staff_detection.mp4        # Single highest score
├── result_staff_detection_multi.mp4
└── other visualisations

## 6. Notes

- The sticky tracking version produces the most stable trajectory and is recommended as the main solution.
- The multiple-staff version is included as an extra to show that more than one person can wear the logo in the video.
- All parameters (confidence thresholds, matching score, torso ratio, etc.) are clearly documented inside the notebook.

---

**Thank you for the opportunity.**  
I look forward to discussing the solution in more detail during the interview.
