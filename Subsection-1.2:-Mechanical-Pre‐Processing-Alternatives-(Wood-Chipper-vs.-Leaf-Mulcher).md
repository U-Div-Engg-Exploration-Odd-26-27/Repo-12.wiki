### ⚙️ Mechanical Design

#### **Pre-Processing Shredder**
Evaluating pulverization mechanisms to balance operational limits:

*   **Leaf Mulchers**
    *   Optimized for lightweight leaves/twigs.
    *   Rapidly reduces low-density waste volume.
    *   Fails on materials larger than small twigs.
*   **Wood Chippers**
    *   High-torque, heavy blade assembly units.
    *   Cuts organic branches up to 3 inches thick.
    *   Oversized/inefficient for soft kitchen waste.

<details>
<summary>💡 <b>Integration Strategy</b></summary>

*   **Hybrid Dual-Shaft Setup**
    *   Uses low-speed, high-torque cutting loops.
    *   Processes tough, fibrous organic twigs easily.
    *   Applies close-clearance shearing profiles.
    *   Homogenizes soft waste without clogging.
</details>

***

### 📚 References
*   [1] "Selecting Mechanical Pre-Processing Equipment: Wood Chippers versus Leaf Mulchers for Yard Waste," *Mehanis Industrial Guides*, vol. 34, no. 2, pp. 112-115, 2025.

***

# Rotary Shredder Subsystem - Organic Compost Machine

<img width="650" height="600" alt="Screenshot (101)" src="https://github.com/user-attachments/assets/480b73f8-c430-412a-9c64-1e00ba9cc9d2" />

## Abstract
This repository documents the design, mechanical calculations, and bill of materials for the *Rotary Shredder Subsystem* developed for our first-year engineering compost machine prototype. The module focuses on processing soft, high-moisture organic kitchen waste (fruit scraps, vegetable peels) with minimal energy input.

## Key Engineering Features
* *Optimized Shear Geometry:* Utilizes SS 304 micro-perforated drums to tear rather than crush pulpy tissue.
* *Low Power Threshold:* Compatible with manual hand-crank operation or a low-RPM single-phase AC gear motor integration.
* *Corrosion Resistant:* Built using food-grade plastics and stainless steel to withstand organic acid breakdown.

<img width="600" height="636" alt="Screenshot (102)" src="https://github.com/user-attachments/assets/1b8e5f89-f2da-4aeb-a895-b269baee6f0a" />


## Abstract
This module integrates a high-speed motorized cutting mechanism to process soft, pulpy kitchen waste (carrot peels, fruit remnants) for our engineering compost machine prototype. By utilizing an overhead motor drive and dual-tier stainless steel blades, it achieves rapid, uniform size reduction with minimal manual intervention.

## Key Engineering Features
* *Dual-Tier Shear Action:* Multi-level stainless steel (SS 304) blades prevent settling and ensure complete volume processing.
* *Overhead Motor Architecture:* Keeps electrical and mechanical drive components isolated from organic moisture and acids.
* *Rapid Cycle Time:* Macerates soft organic loads in under 30 seconds to optimize surface area for aerobic microbial digestion

***

<img width="869" height="570" alt="Screenshot (103)" src="https://github.com/user-attachments/assets/a2e0e1a8-d684-4068-a329-2033a37d0272" />

# Prototype 3: Heavy-Duty Vertical Drum Shredder

## Mechanical Specifications
* *Dimensions:* $180\,\text{mm}$ diameter $\times 320\,\text{mm}$ height
* *Materials:* Rolled SS 304 sheet metal drum, high-RPM direct-drive motor, base cross-blade assembly.
* *Drive:* Direct-coupled high-RPM electric motor with bottom gravitational discharge chute.

## Pros & Cons
* *Mechanical Pros:* High volumetric capacity; continuous bottom-chute gravitational discharge eliminates internal accumulation.
* *Mechanical Cons:* High risk of dynamic imbalance and mechanical vibration at high RPM; sticky pulpy matter can cake against inner walls.
* *Safety Pros:* Gravity-drop design keeps hands far away from active cutting zones.
* *Safety Cons:* Open top/bottom discharge configurations present high blade exposure risks, requiring mandatory safety interlock switches.

