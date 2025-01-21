Arrow Firing Device Motor and Force Calculations

Parameters of the Device:

DC Motor: Selected motor speed = 30 RPM

Linkage Mechanism: Uses an acrylic sheet, foam board, nuts, bolts, screws, and other components.

Arrow Firing Force Requirements:

Estimated force needed to launch the arrow horizontally.

Coefficient of friction between sliding surfaces = 0.2 (assumed).

Step-by-Step Motor Calculation for Arrow Firing Device
![image](https://github.com/user-attachments/assets/7aeadcd5-fe85-4927-8ef4-08c970b0a93e)
Total mass in kg: 562.76 / 1000 = 0.563 kg

Total weight (N): 0.563 kg × 9.81 m/s² = 5.52 N

Step 2: Frictional Force to Overcome

Coefficient of friction (µ): 0.2

Normal force (N): 5.52 N

Frictional force = µ × Normal force = 0.2 × 5.52 = 1.104 N

Step 3: Torque Requirements

Distance from pivot to point of arrow-firing mechanism (lever arm): 0.1 m (assumed)

Torque (T) = Frictional force × lever arm

T = 1.104 N × 0.1 m = 0.1104 N-m (110.4 N-mm)

Step 4: Safety Factor

Factor of safety (FoS): 1.5

Total torque = Torque × FoS = 110.4 N-mm × 1.5 = 165.6 N-mm

Step 5: Power Required by Motor

Motor speed: 30 RPM

Torque: 165.6 N-mm

Power (P) = (2π × Torque × Speed) / 60

P = (2 × 3.141 × 165.6 × 30) / 60 = 0.519 W (approx)

Step 6: Selected DC Motor (X-Axis)

Torque rating: 200 N-mm (higher than calculated torque with FoS).

Power: 1 W (greater than required power).

Speed: 30 RPM.

Y-Axis Calculations

Step 1: Mass of Components (Y-Axis)
![image](https://github.com/user-attachments/assets/ee437f21-ddc1-42fa-87a4-7cb707bb605a)
Total mass in kg: 53.55 / 1000 = 0.0536 kg

Total weight (N): 0.0536 kg × 9.81 m/s² = 0.526 N

Step 2: Frictional Force to Overcome

Coefficient of friction (µ): 0.2

Normal force (N): 0.526 N

Frictional force = µ × Normal force = 0.2 × 0.526 = 0.105 N

Step 3: Torque Requirements

Distance from pivot to lever (lever arm): 0.05 m (assumed)

Torque (T) = Frictional force × lever arm

T = 0.105 N × 0.05 m = 0.00525 N-m (5.25 N-mm)

Step 4: Safety Factor

Factor of safety (FoS): 1.5

Total torque = Torque × FoS = 5.25 N-mm × 1.5 = 7.88 N-mm

Step 5: Selected DC Motor (Y-Axis)

Torque rating: 10 N-mm (higher than calculated torque with FoS).

Power: 0.05 W.

Speed: 30 RPM


Z-Axis Calculations

Step 1: Mass of Components (Z-Axis)
![image](https://github.com/user-attachments/assets/baa541bc-3b09-4ba5-86b2-bda67b1f13df)

Total mass in kg: 9.0 / 1000 = 0.009 kg

Total weight (N): 0.009 kg × 9.81 m/s² = 0.088 N

Step 2: Frictional Force to Overcome

Coefficient of friction (µ): 0.2

Normal force (N): 0.088 N

Frictional force = µ × Normal force = 0.2 × 0.088 = 0.0176 N

Step 3: Torque Requirements

Distance from pivot to lever (lever arm): 0.02 m (assumed)

Torque (T) = Frictional force × lever arm

T = 0.0176 N × 0.02 m = 0.000352 N-m (0.352 N-mm)

Step 4: Safety Factor

Factor of safety (FoS): 1.5

Total torque = Torque × FoS = 0.352 N-mm × 1.5 = 0.528 N-mm

Step 5: Selected DC Motor (Z-Axis)

Torque rating: 10 N-mm (higher than calculated torque with FoS).

Power: 0.05 W.

Speed: 30 RPM.


![image](https://github.com/user-attachments/assets/7aabd07a-01f8-494e-9e5d-225b9b395e95)

Final Motor Specifications

Motor Type: Brushed DC Motor

Speed: 30 RPM

Torque: Varies by axis (maximum: 200 N-mm for X-axis).

Power: Varies by axis (maximum: 0.519 W for X-axis).

Voltage: 12 V

Current: 0.5 A



