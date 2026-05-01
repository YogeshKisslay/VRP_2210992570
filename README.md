# Optimizing Last-Mile Logistics under Complex Constraints: A Comparative Analysis of Modern VRP Engines in Dense Urban Topologies

## Project Details
* **Name:** Yogesh Kisslay
* **Roll Number:** 2210992570
* **Project Type:** Research Paper (CO-OP Project at Industry - Module-2)
* **Current Status:** Completed (Submitted for publication at ICRAET-2026)

## Team Details
* **Student / Lead Researcher:** Yogesh Kisslay (Chitkara University)
* **University Mentor:** Isha Kansal (Chitkara University)

## Repository Contents
This repository contains all the final deliverables for my 8th-semester industry project evaluation:

* **`Contraint-SolverVRP/`**: Contains the scripts and configurations used for Gaussian data generation, OSRM travel matrix processing, and the implementation of the four optimization engines (Google OR-Tools, PyVRP, VROOM, and Timefold).
* **`Research_Paper.pdf`**: The complete, IEEE-formatted research paper detailing the empirical evaluation of VRP solvers (PyVRP, OR-Tools, VROOM, Timefold) using real-world OSRM data.
* **`COOP2-Project Report.docs`**: The official, formatted university CO-OP project report.
* **`COOP2-PPT.pptx`**: The slide deck summarizing the problem statement, methodology, and benchmarking results.
* **`Acceptance_Letter.pdf`**: The official conference acceptance/submission confirmation letter.

## Abstract Summary
This project evaluates how different optimization engines handle large-scale, real-world deliveries (1,000+ orders) when constrained by actual urban road networks and strict labor laws (e.g., mandatory driver breaks). The study integrates the Open Source Routing Machine (OSRM) to replace Euclidean distances with highly accurate travel cost matrices. The findings establish a clear decision framework highlighting the trade-offs between pure algorithmic efficiency (distance minimization) and strict operational compliance.