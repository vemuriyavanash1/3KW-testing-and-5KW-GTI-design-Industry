# 3KW-testing-and-5KW-GTI-design-Industry
Photos and bench-test videos of power and control PCBs for SiC-based grid-tied inverters (3 kW and 5 kW class), showing hardware build and validation. Up to 95% measured conversion efficiency. images of PCB videos only; no design files as they are compant property and Zenverter reserves all rights on schematics, gerbers and designs
Block 1: DC-link ripple

Single-phase power flow produces a ripple at twice the grid frequency (100 Hz) on the DC link.

Parameter	Value
Power	3 kW
Bus voltage	400 V
Capacitance	3 × 470 µF = 1.41 mF
Ripple frequency	100 Hz
Ripple current peak: I_pk = P / V_bus = 7.5 A
Ripple voltage: ΔV_pp = 2 · I_pk / (2π · f · C) = 16.9 V
Ripple current per capacitor: I_pk / √2 / 3 = 1.77 A rms

Design check: confirm the capacitor ESR and rated ripple current against the datasheet at maximum ambient temperature.

Block 2: DC-link bleeder discharge
Parameter	Value
Initial bus voltage	400 V
Bleeder resistance	18 kΩ
Capacitance	1.41 mF
Time constant: τ = R · C = 25.4 s
Time to reach 60 V: t = τ · ln(400 / 60) = 48.2 s
Bleeder dissipation at 400 V: V² / R = 8.9 W

Design check: compare the discharge time with the requirement in the applicable safety standard, and confirm the resistor's power and voltage rating.

Block 3: Bus voltage divider for an ADC
Parameter	Value
Top resistor	3 × 200 kΩ
Sense resistor	3.3 kΩ
ADC full scale	3.3 V
Gain: k = 3.3k / 603.3k = 5.47 mV/V
ADC full scale corresponds to 3.3 / 0.00547 = 603 V
Bus voltage	Expected ADC voltage
100 V	0.547 V
200 V	1.094 V
400 V	2.188 V
500 V	2.735 V

A unity-gain buffer and a clamp diode protect the ADC input.

Design check: confirm the clamp does not conduct in normal operation.

Block 4: Over-current protection
Parameter	Value
Shunt	5 mΩ
Amplifier gain	12.5
Comparator reference	2.5 V
Sensitivity: 5 mΩ × 12.5 = 62.5 mV/A
Trip current: 2.5 V / 62.5 mV/A = 40 A
Rated peak current at 5 kW, 230 V: √2 · 5000 / 230 = 30.7 A
Margin: (40 − 30.7) / 30.7 ≈ 30%

Design check: re-evaluate the margin with switching ripple added and at low grid voltage, where current rises for the same power.

Block 5: Buck converter for an auxiliary rail
Parameter	Value
Input	20 V
Output	12 V
Switching frequency	100 kHz
Inductor	68 µH
Output capacitor	470 µF
Duty cycle: D = 12 / 20 = 0.6
Inductor ripple: ΔI = (V_in − V_out) · D / (L · f) = 0.71 A
Output ripple (ideal capacitor): ΔV = ΔI / (8 · f · C) ≈ 1.9 mV

Design check: real output ripple is dominated by capacitor ESR, so include ESR when verifying, and compare start-up overshoot with the maximum input rating of downstream parts.
<img width="1600" height="1200" alt="ZCD 3KW" src="https://github.com/user-attachments/assets/b947fc72-8ccb-402e-b2b7-1b192a4136bc" />


https://github.com/user-attachments/assets/f4d7e433-0e21-4c29-ae78-9bbc7f2aa77b






