# 3KW-testing-and-5KW-GTI-design-Industry
Photos and bench-test videos of power and control PCBs for SiC-based grid-tied inverters (3 kW and 5 kW class), showing hardware build and validation. Up to 95% measured conversion efficiency. images of PCB videos only; no design files as they are companie's property and Zenverter reserves all rights on schematics, gerbers and designs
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

Block 6: PV current amplifier (low-side shunt)

Goal: scale a unidirectional PV current of up to 36 A to the 0-3.3 V ADC range.

Steps

Choose the maximum current: 3 kW at 100 V minimum MPPT voltage = 30 A, plus 20% margin = 36 A.
Choose a shunt: 2 mΩ.
Set the ADC target at maximum current: about 3.0 V (leaves 0.3 V headroom).
Gain: G = 3.0 / (0.002 × 36) = 41.7. Use a non-inverting amplifier with Rf = 40 kΩ, Rg = 1 kΩ, so G = 41.
Sensitivity: 0.002 × 41 = 82 mV/A. At 36 A the output is 2.95 V.
Shunt dissipation: I²R = 36² × 0.002 = 2.6 W. Choose a shunt rated at 5 W or more.

Design check: amplifier input offset adds error of V_os / 82 mV/A; for 1 mV offset that is about 12 mA.

Block 7: Grid voltage sense (differential, mid-rail offset)

Goal: map a ±368 V peak grid waveform (260 Vrms maximum) to a 0-3.3 V ADC input centred on 1.65 V.

Steps

Maximum peak: 260 × √2 = 367.7 V.
Allow ±1.42 V swing around 1.65 V (leaves about 0.23 V at each rail).
Required gain: 1.42 / 367.7 = 3.86 mV/V.
Input network: 4 × 330 kΩ per leg = 1.32 MΩ (several resistors share the voltage stress).
Difference amplifier feedback resistor: Rf = 5.1 kΩ, giving 5.1k / 1.32M = 3.864 mV/V.
Mid-rail reference of 1.65 V from a buffered divider.
Grid voltage	Peak	Output swing around 1.65 V
180 Vrms	254.6 V	±0.984 V
230 Vrms	325.3 V	±1.257 V
260 Vrms	367.7 V	±1.421 V

Design check: total dissipation at 260 Vrms is 260² / 2.64 MΩ = 26 mW; confirm the working voltage rating of each resistor.

Block 8: Zero-cross detector timing

Goal: estimate the timing error of a comparator-based zero-cross detector at 50 Hz.

Steps

Filter delay for an RC low-pass: R = 10 kΩ, C = 10 nF, τ = 100 µs. Phase lag: atan(2π × 50 × 100 µs) = 1.8°, a delay of about 100 µs.
Comparator offset error: t_err = V_os / (V_pk · ω). For a 1.4 V peak signal and 20 mV equivalent offset, t_err = 0.02 / (1.4 × 314.2) = 45.5 µs, or about 0.82°.
Add hysteresis so noise near zero cannot cause multiple edges.

Design check: the total delay (filter plus offset) should be compensated in firmware or kept small compared with the PLL's required phase accuracy.

Block 9: NTC temperature interface

Goal: read a heatsink NTC with a 3.3 V ADC.

Parameter	Value
NTC	10 kΩ at 25 °C, B = 3950 K
Pull-up	10 kΩ to 3.3 V
Equation	R(T) = 10k · exp(B · (1/T − 1/298.15)), T in kelvin
Output	V = 3.3 · R_ntc / (10k + R_ntc)
Temperature	NTC resistance	ADC voltage
0 °C	33.6 kΩ	2.544 V
25 °C	10.0 kΩ	1.650 V
50 °C	3.59 kΩ	0.871 V
85 °C	1.09 kΩ	0.323 V
100 °C	698 Ω	0.215 V

Resolution at 100 °C (12-bit ADC, 0.806 mV per count): slope about −5.7 mV/K, so one count is about 0.14 K.

Design check: confirm resolution is adequate at the derating and over-temperature trip points.

Block 10: Fan drive (low-side switch)

Goal: switch a 12 V, 0.25 A fan (3 W) from a 3.3 V logic pin.

Steps

Choice of device: a power BJT with forced gain of 20 needs 0.25 / 20 = 12.5 mA of base current, which is more than a typical logic pin can supply. Use a logic-level N-channel MOSFET instead.
MOSFET with Rds(on) = 100 mΩ at 3.3 V gate drive: conduction loss 0.25² × 0.1 = 6 mW.
Gate resistor 100 Ω, gate pull-down 100 kΩ so the fan stays off at reset.
Add a freewheeling diode across the fan, rated for at least the fan current and 12 V.

Design check: confirm Vgs(th) is well below 3.3 V and that Rds(on) is specified at that gate voltage.

Block 11: Isolated gate-drive bias supply

Goal: size an isolated supply for SiC MOSFET gate drivers.

Parameter	Value
Gate charge	100 nC
Gate voltage swing	+18 V / −4 V = 22 V
Switching frequency	50 kHz
Switches	4

Steps

Gate drive power per switch: P = Q_g · ΔV · f_sw = 100 nC × 22 V × 50 kHz = 0.11 W.
Average current per switch: 0.11 / 22 = 5 mA.
Total for four switches: 0.44 W. With a 2× margin for driver quiescent current and losses, size the bias supply for about 1 W.
Peak gate current with Rg = 5 Ω: 22 / 5 = 4.4 A; confirm the driver can supply this.

Design check: each switch needs its own isolated, floating supply for the high-side devices.

Block 12: PV boost inductor

Goal: size the boost inductor for a 3 kW, 100-400 V input boost stage.

Parameter	Value
Output voltage	400 V
Power	3 kW
Switching frequency	50 kHz
Target ripple	20% of input current at worst case

Steps

Ripple is largest at Vin = Vout / 2 = 200 V, where D = 0.5 and I_in = 15 A.
Allowed ripple: 0.2 × 15 = 3 A.
Inductance: L = Vin · D / (ΔI · f_sw) = 200 × 0.5 / (3 × 50 kHz) = 667 µH. Choose 680 µH.
At 100 V input (D = 0.75, I_in = 30 A): ripple = 100 × 0.75 / (680 µH × 50 kHz) = 2.2 A, peak current 31.1 A.
Stored energy at peak: 0.5 × 680 µH × 31.1² = 0.33 J; use this to select a core.
Copper loss estimate for R_dc = 20 mΩ at 30 A: 18 W.

Design check: confirm the core does not saturate at 31 A plus tolerance, and estimate core loss from the manufacturer's loss curves.

Block 13: Input LC filter

Goal: attenuate switching-frequency ripple by about 40 dB.

Steps

A second-order LC filter attenuates at 40 dB per decade above its corner.
For 40 dB at 50 kHz the corner is f_c = 50 kHz / 10 = 5 kHz.
Choose L = 1 mH. Then C = 1 / ((2π · 5 kHz)² · 1 mH) = 1.01 µF. Use 1 µF.
Check: f_c = 1 / (2π√(1 mH × 1 µF)) = 5.03 kHz, attenuation at 50 kHz ≈ 39.9 dB.

Design check: add damping to avoid a resonance peak, and confirm the capacitor voltage rating and ripple current rating.

Design check: real output ripple is dominated by capacitor ESR, so include ESR when verifying, and compare start-up overshoot with the maximum input rating of downstream parts.
<img width="1600" height="1200" alt="ZCD 3KW" src="https://github.com/user-attachments/assets/b947fc72-8ccb-402e-b2b7-1b192a4136bc" />


https://github.com/user-attachments/assets/f4d7e433-0e21-4c29-ae78-9bbc7f2aa77b






