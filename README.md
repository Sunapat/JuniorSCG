# Leg Swelling Monitoring Tool

A web-based application that helps doctors monitor leg swelling: a patient list, leg photos, and an interactive 3D visualization program displaying leg models and volume.
Developed by an undergraduate project in the ICT program, Mahidol University.
In collaboration with other AI teams.

**Live Demonstration:** <demo> (Demonstration users: `doctor1` / `admin`, password `demo1234`; all data is synthetic)

![3D Result](docs/3d-result.png)

## Problem
Hospitals often lack easily accessible tools for direct leg volume measurement. Doctors typically rely on visual observation or measuring circumference with a tape measure, which cannot reliably detect subtle changes.
CT can measure volume, but is only used when medically indicated. This project explores web-based tools.
3D Leg Modeling from Phone Photos

## Contents of this Repository:
| Section | Who | State |

|---|---|---|

| `web/`: Login, Role-based patient list with search function, Examination form with photo verification (6-12 photos), 3D file viewer for .ply/.stl with mesh volume | I | Completed (simulation data) |

| Client for AI processing services (upload, frame verification, run, download mesh + volume) | I | Completed writing Tested locally |

| System Analysis and Design Documentation, Figma Screenshots | I | Completed (Not in this repository) |

| `compute/`: 3D Visualization Pipeline and FastAPI Service | AI Team (`compute/CREDITS.md`) | Built by them |

| Backend (JWT Authentication, RBAC, Database), Visit History, PDF Reports, Cut Plane Verification, Admin Console | None | Planned |

## Planned System
- **Administrator:** Manage centralized patient registry and physician assignment.

- **Physician:** Provide care only to assigned patients. Upload images, run 3D visualizations, review the last 10 visits, export PDF reports. Patients do not need to log in.
- **Pipeline (7 steps, GPU):** Gate Frame Determination (ArUco + DINO Grounding + SAM), VGGT Inference, Point Cloud, Segmentation, Texture Reconstruction, Waterproofing, Volume Calibration against ArUco Reference Box.

- AI Team Aiming for a volumetric error of approximately 3%. Preliminary results are from a small sample size and are not yet validated. This project does not measure accuracy.

- Clinical field testing is planned, awaiting ethics committee approval.

## Technology
Web: React, TypeScript, Vite, Three.js Processing (by AI team): Python, PyTorch, FastAPI

## Implementation
`cd web && npm install && npm run dev` See `web/README.md` for more real-pipeline modes (optional)

## What I Learned / Next Steps
- <1-2 actual sentences>
- Next: Backend with server-side access control, cut-plane monitoring, exam history logging, PDF reporting.
