---
layout: project
title: Torque Wrench Design
description: materials final hw
technologies: MATLAB, ANSYS Mechanical, Ansys Granta EduPack, Autodesk Fusion
pdf: /assets/torque_wrench_report.pdf
image: /assets/images/4476.png
---
Overview

The final design project for MAE 3270 (Mechanics of Engineering Materials) was to design a non-ratcheting, 3/8 inch drive, horizontally indicating torque wrench rated for 600 in-lbf. The wrench reads torque from the sideways deflection of its handle, so the goal was to maximize that deflection while making sure the wrench would not fail.

The design had to meet four requirements:

At least 1 inch of load-point deflection at the rated torque of 600 in-lbf
A safety factor of 2 against yielding or brittle failure
A safety factor of 2 against crack growth from an assumed 0.04 in crack
A fatigue safety factor of 1.5 under a fully reversed torque of ±600 in-lbf for 10⁵ cycles

Cost, machinability, weight, recyclability, and corrosion resistance were also considered, using material data from Ansys Granta EduPack.

I worked with Mamadou Barry. I analyzed the provided baseline design (M42 steel) an FEM model in ANSYS. The baseline failed both the deflection and the crack growth requirements. Using the modified CAD made by Mamadou, I checked it with FEM in ANSYS and with the MATLAB code.

[View Our Report]({{ "assets/torque_wrench_report.pdf" | relative_url }})