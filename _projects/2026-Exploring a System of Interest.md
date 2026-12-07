---
layout: project
title: Fluid- Mechanical Dissection
description: fluids hw 9
technologies: N/A
pdf: /assets/MAE3260 Final Report.pdf
image: /assets/images/clifford4.avif
---

# The Boat That Conquers The Seven Seas

This project explores the dynamics and control of an autonomous boat based on Cornell AutoBoat's 2026 vessel, Scooby. Our group modeled the boat's yaw motion, estimated its parameters, and designed a heading controller in MATLAB. My individual contribution focuses on analyzing the boat's open-loop step and frequency responses, including how periodic disturbances such as waves reflecting off pool walls affect its heading.

<iframe src="assets/MAE3260 Final Report.pdf" width="100%" height="800px" style="border: none;">
  This browser cannot display the PDF. <a href="MAE3260_Final_Report.pdf">Download the report</a>.
</iframe>

## My Contribution

Using the parameters estimated by my teammate Adam Zakhir and the model derived by Anthony Wang, I reduced the boat's dynamics to a first-order yaw-rate model with a time constant of about 0.75s. I analyzed its step response, showing that yaw rate settles without overshoot while heading keeps ramping and never settles on its own. I then used Bode plots to find the corner frequency (about 1.33 rad/s) and to show how uncertainty in the damping coefficient shifts the low-frequency gain. Finally, I simulated the heading response to sinusoidal disturbance torques below, at, and above the corner frequency. Slow disturbances move the heading the most, while fast ripples are filtered out by the hull's inertia. This motivates the closed-loop controller designed by Jawad Mohamed.

**Skills demonstrated:** ODEs and transfer functions, step response, frequency response and Bode plots, and sensitivity to parameter uncertainty.

## Team

- **Adam Zakhir:** parameter estimation (rotational inertia and damping)
- **Anthony Wang:** ODE and transfer function model, block diagram
- **Jawad Mohamed:** closed-loop PD heading controller
- **Mehrab Hossain:** step and frequency response analysis
