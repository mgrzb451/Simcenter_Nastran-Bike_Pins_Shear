# Simcenter Nastran - Bike Frame Pins Analysis
A problem from my materials textbook I was analysing yielded an interesting comparison between rigid RBE2 and interpolated RBE3 elements' impact on the simulation.

# Manual Analysis
<img width="1079" height="568" alt="image" src="https://github.com/mgrzb451/Simcenter_Nastran-Bike_Pins_Shear/blob/main/outputs/hand_calc.jpg" />

# 3D Model
<img width="981" height="813" alt="image" src="https://github.com/mgrzb451/Simcenter_Nastran-Bike_Pins_Shear/blob/main/outputs/3d.jpg" />
<img width="992" height="1056" alt="image" src="https://github.com/mgrzb451/Simcenter_Nastran-Bike_Pins_Shear/blob/main/outputs/render.jpg" />

# Simulation Setup
The analysis is ran on the two pins. The given force is applied at a remote point and transferred to the pins using eitehr **Rigid RBE2** ord **Interpolated RBE3** 1D Elements
<img width="1102" height="726" alt="image" src="https://github.com/mgrzb451/Simcenter_Nastran-Bike_Pins_Shear/blob/main/outputs/fem.jpg" />

# Results
⬅ RBE2 Case on the left ⏸ RBE3 Case on the right ➡

## Displacement
We can observe how each node connected with RBE2s follows the movement of the Force point exactly. Conversly RBE3 connected nodes move as though the force were distributed individually on each.
Curiously I think the real world pins would behave much more like the RBE2 structure since the length of the pin would be supported by the piston lug or a bushing. This is also the situation the manual analysis resembles much more closely.
Yet the results achieved with RBE3s are closer to those calculated manually 🤔
<img width="1510" height="820" alt="image" src="https://github.com/mgrzb451/Simcenter_Nastran-Bike_Pins_Shear/blob/main/outputs/displacement.gif" />

## Shear Stress in Pin B
The results are labeled as _Max Shear_ however they're not trully Max Shear but **pure transverse shear XZ** (the book called them max shear, so for consitency's sake...)
<img width="1326" height="587" alt="image" src="https://github.com/mgrzb451/Simcenter_Nastran-Bike_Pins_Shear/blob/main/outputs/pin_B_shear.jpg" />

## Shear Stress in Pin C
<img width="1495" height="664" alt="image" src="https://github.com/mgrzb451/Simcenter_Nastran-Bike_Pins_Shear/blob/main/outputs/pin_C_shear.jpg" />

# Observations & Conclusions
<img width="626" height="180" alt="image" src="https://github.com/mgrzb451/Simcenter_Nastran-Bike_Pins_Shear/blob/main/outputs/results.jpg" />
Both cases yielded results that differ from the theoretical. I attribute that to the great simplifications inherent in the textbook problem that the FEA software doesn't allow to be easily replicated (thankfully! 😅).
The achieved results show a much greater accuracy of the RBE3 Case, eventhough as stated before I think the real world pins would behave much more like the RBE2 structure.
Interestingly the RBE3 case also maintained consistency in its discrepancy relative to the direction of the shearing force, while RBE2 showed an increase in relative error with the increase of the 1D element's distance from the Nodes.



