# Hoarding Dimensions Calculator (Showcase)

> **Note:** This repository is a **project showcase** only. The source code is **confidential** as the solution was delivered for a government body.

## Overview
A computer vision tool that computes **real-world dimensions** of outdoor hoardings from a single image. Built to streamline field measurement, reduce manual errors, and speed up approvals.

## My Role
- End-to-end development (backend + frontend)
- Computer vision pipeline (detection, scaling, measurement)
- UI for manual corner selection and review
- Deployment & documentation

## Key Features
- **Reference-based scaling:** Detects a red reference square/board to convert pixels → feet.
- **Manual corner marking:** Drag four points to corners when auto-detect is uncertain.
- **Instant computation:** Calculates width, height, and area in real-world units.

## How It Works (High-Level)
1. **Upload photo** of the hoarding.
2. **Scale** is established using a known-size red board (or entered manually if needed).
3. **Corner selection:** Drag and adjust four corner points.
4. **Compute dimensions** from calibrated pixel distances.
5. **Export/record** the results.

## Tech Stack
- **Backend:** Python, Flask, OpenCV  
- **Frontend:** HTML, CSS, JavaScript  
- **Other:** Image processing, perspective transforms, calibration, machine learning

## Impact
- Reduced on-site measurement time and errors
- Digitized record-keeping for inspections and approvals
- Assisted in tax calculation (per square foot)

## Future Enhancements
- Curved surface measurement support  
- More robust auto-corner detection  
- Analysis of hoarding capability to withstand wind pressure

## Confidentiality
This project was delivered to a **government body**. **Source code is not shared** in this repository. For a walkthrough or demo, please contact me.

## Contact
**Nashrah Khan**  
MCA Student • 2025 BCA Graduate • Python/Flask/OpenCV  
Email: nashrahkhan119@gmail.com | LinkedIn: [linkedin.com/in/nashrahkhan](https://linkedin.com/in/nashrahkhan)
