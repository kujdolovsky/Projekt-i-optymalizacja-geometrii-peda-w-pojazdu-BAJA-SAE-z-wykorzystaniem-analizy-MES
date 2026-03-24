# Design and FEA Simulation of a Brake Pedal for BAJA SAE Vehicle

## Project Overview
This project presents the design, optimization, and structural verification of a lightweight brake pedal assembly intended for a BAJA SAE vehicle.  

A **Finite Element Analysis (FEA)** was conducted to validate the structural integrity of the component under realistic loading conditions while maintaining minimal mass and manufacturability.

---

## Design Objectives
The design process was driven by the following engineering requirements:

- Mechanical advantage ratio: **3:1**
- Maximum applied load: **2 kN**
- Minimum safety factor: **≥ 1.5**
- Target mass: **< 300 g**
- Manufacturing constraints:
  - Suitable for **3-axis CNC machining**
  - Simple and cost-effective geometry

---

## Tools & Technologies
- **CAD Modeling:** Autodesk Inventor / SolidWorks
- **FEA Simulation:** ANSYS Workbench (Static Structural)
- **Analysis Type:** Linear static structural analysis

---

## Modeling Approach & Methodology

### Material Properties
The pedal was modeled using **Aluminum 6060-T6** with the following properties:
- Yield strength: **160 MPa**
- Ultimate tensile strength: **190 MPa**
- Density: **2.7 g/cm³**

### Boundary Conditions & Loading
- Symmetry applied to reduce computational cost
- Supports:
  - Cylindrical supports at pivot locations
  - Fixed supports at mounting interfaces
- Load case:
  - **1000 N applied to the half-model**, representing a total load of **2 kN**
- Contact definitions:
  - Bonded contacts
  - Frictional contacts (μ = 1.0) between pedal pad and arm

### Mesh Convergence Study
A mesh refinement study was performed to ensure solution accuracy.

![Final mesh showing convergence](https://github.com/user-attachments/assets/bbd04676-5a56-4bf8-96f3-06dcb25e55f6)

- Nodes: **120,295**
- Elements: **33,088**
- Convergence criterion: **< 2% change in key stress results**

---

## Design Evolution

![Previous and final versions of the pedal](https://github.com/user-attachments/assets/83f2363b-c1a9-40f7-8c3f-358056254787)

- Iterative optimization to reduce mass, improve stress distribution, and remove stress concentrations

---

## Results

### Stress Analysis (von Mises)
![Von-Mises stress distribution](https://github.com/user-attachments/assets/91148a64-c91f-4e4a-884f-d6605f2bc7d1)

- Maximum stress: **102.65 MPa**
- Material yield strength: **160 MPa**
- ✅ Stress below yield limit ensures elastic behavior

### Deformation & Safety Factor
![Total deformation](https://github.com/user-attachments/assets/367ef497-e41c-4bc1-a2ad-05755f7be24d)
![Safety factor distribution](https://github.com/user-attachments/assets/bfb079a7-5fc2-4953-9d5f-e79bc54f4fc4)

- Maximum deformation: **1.07 mm**
- Minimum safety factor: **1.57**
- ✅ Meets design requirement of SF ≥ 1.5

### Mass Verification
- Total mass: **0.247 kg**
- ✅ Below target 300 g and competitive with commercial pedals

---

## Sensitivity & Limitations
- Using fully fixed support instead of cylindrical leads to local stress up to **131.05 MPa**
- Results depend on:
  - Contact assumptions
  - Boundary condition simplifications
  - Linear material model (no plasticity considered)

---

## Conclusion
The brake pedal design satisfies all engineering requirements:
- Structural strength ✔️
- Safety factor ✔️
- Mass target ✔️
- Manufacturability ✔️

The component is **ready for prototyping and physical validation**.
