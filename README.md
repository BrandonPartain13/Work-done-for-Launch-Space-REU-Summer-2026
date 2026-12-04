# LAUNCH-SPACE REU – Summer 2026: Structured CFD Mesh Generation

This repository documents my undergraduate aerospace research in Iowa State University’s Department of Aerospace Engineering through the **NASA Iowa Space Grant Consortium (ISGC) LAUNCH-SPACE REU** program.

## Project Overview
My research focused on **structured computational mesh generation** for Computational Fluid Dynamics (CFD) using **BMSH** (Block-Structured Mesh Generator). Over the course of the summer, I developed and refined **2D C-grid topologies for NACA 0012 airfoils** aimed at micro-air vehicle aerodynamic simulations, progressing from primitive geometric test cases (triangles and wedges) to full airfoil topologies and high-performance computing (HPC) simulation workflows.

## Technical Skills & Tools
* **Languages & Environments:** Python, Jupyter Notebook
* **CFD & Mesh Generation:** Block-Structured Mesh Generation (BMSH), Structured C-Grid Topologies, TOML Geometry Configuration
* **Compute & Visualization:** High-Performance Computing (HPC) Clusters, Scientific Visualization

## Repository Structure
* **`/poster`** – Final research poster presented at the Iowa State University LAUNCH-SPACE Symposium
* **`/notebooks`** – Python and Jupyter notebooks used to test, parse, and validate `.toml` mesh geometries
* **`/meshes/naca0012`** – Final structured C-grid topology `.toml` files for NACA 0012 airfoils
* **`/meshes/geometries`** – Foundational geometry definitions (`triangle_v1.toml`, `wedge_geometry.toml`, `wedge_geometry_lines.toml`)
* **`/meshes/archive`** – Iterative development versions and early test configurations

## Acknowledgments
Supported by the **NASA Iowa Space Grant Consortium** and the **Department of Aerospace Engineering at Iowa State University**.
