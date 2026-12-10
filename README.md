# Experiment 4: Half-Wave and Full-Wave Bridge Rectifiers

| **Student Name** | Anish K |
|:---|:---|
| **Register Number** | 26019032 |
| **Date** | 27/11/26 |
| **Batch / Section** | 26ODJ088 |

## Aim

Study half-wave and full-wave bridge rectifiers with and without a capacitor filter, and compare their output waveforms.

## Components and simulation setup

| No. | Component or setting | Example value |
| ---: | --- | --- |
| 1 | Low-voltage AC transformer secondary | 12 V RMS, 50 Hz |
| 2 | Rectifier diodes | Silicon, approximately 0.7 V forward drop |
| 3 | Load resistor, R_L | 1 kΩ |
| 4 | Filter capacitor, C | 470 µF, 25 V |
| 5 | Oscilloscope / Proteus virtual oscilloscope | Input and output traces |
| 6 | Connecting leads | As required |

These values define the reference calculations and waveform illustration below. Use your instructor's assigned component values for the actual Proteus run. Simulate only the isolated low-voltage secondary; never connect a Proteus circuit or a lab board directly to mains.

## Theory

A rectifier converts an alternating input into a unidirectional output. A half-wave circuit passes one input half-cycle; a bridge circuit uses four diodes so the load current flows in the same direction on both half-cycles. A capacitor connected across the load charges near each output peak and discharges through the load between peaks, reducing ripple.

For an ideal sinusoidal secondary with peak voltage V_m:

| Quantity | Half-wave, no filter | Full-wave bridge, no filter |
| --- | ---: | ---: |
| Average output voltage | V_m / π | 2V_m / π |
| RMS output voltage | V_m / 2 | V_m / √2 |
| Ripple frequency | f | 2f |
| Ripple factor | 1.21 | 0.482 |
| PIV per diode | V_m | V_m |

In a practical circuit, the half-wave peak is reduced by one diode drop; the bridge peak is reduced by two diode drops. The approximate small-ripple capacitor-filter relations are:

```text
V_r(pp) ≈ I_L / (f_r C)
γ_half-wave ≈ 1 / (2√3 f R_L C)
γ_bridge ≈ 1 / (4√3 f R_L C)
```

Here f_r is f for half-wave rectification and 2f for bridge rectification. These filter equations assume a sufficiently large R_L C time constant and are estimates.

## Circuit diagrams

The capacitor branch is optional. Omit it for the unfiltered case; connect it in parallel with R_L for the filtered case, observing capacitor polarity.

### A. Half-wave rectifier

![Half-wave rectifier with optional capacitor filter](diagrams/half-wave-rectifier.svg)

The following circuit screenshots are from the [teacher-provided EXP-4 example](https://github.com/aathish-16/EXP-4). They are shown as references and are not captures of this report's own Proteus run.

**Example half-wave rectifier without filter**

![Example half-wave rectifier circuit without filter](https://github.com/user-attachments/assets/a92c8e72-2cac-46ce-a1f5-6027e8a36c94)

**Example half-wave rectifier with filter**

![Example half-wave rectifier circuit with filter](https://github.com/user-attachments/assets/d563b73d-4129-4538-8a70-5ab8f8f0a607)

### B. Full-wave bridge rectifier

![Full-wave bridge rectifier with optional capacitor filter](diagrams/bridge-rectifier.svg)

**Example full-wave bridge rectifier without filter**

![Example full-wave bridge rectifier circuit without filter](https://github.com/user-attachments/assets/625b2c34-09fd-484f-ad30-4018cfbcaf2c)

**Example full-wave bridge rectifier with filter**

![Example full-wave bridge rectifier circuit with filter](https://github.com/user-attachments/assets/18e06425-d746-4674-bef8-76edcc81e203)

## Procedure

1. In Proteus, set an isolated 12 V RMS, 50 Hz secondary source and connect R_L = 1 kΩ.
2. Build the half-wave circuit without C. Observe the secondary input and load output on the virtual oscilloscope.
3. Add C = 470 µF in parallel with R_L. Observe the change in the output ripple.
4. Build the four-diode bridge circuit and repeat the observations without and with the capacitor.
5. Record the actual Proteus values for average output, RMS output, and peak-to-peak ripple. Keep the same source and load settings when comparing the four cases.
6. Save screenshots of your own Proteus circuits and oscilloscope traces if your lab submission requires experimental evidence. The example screenshots below are reference material only.

## Reference waveform and observation table

The figure is a calculated reference illustration for the example settings above. It is not a Proteus screenshot or a recorded bench measurement. Real Proteus results vary with diode models, transformer resistance, and component values.

![Ideal rectifier waveforms and illustrative capacitor-filter outputs](diagrams/reference-waveforms.svg)

For the example setup, V_m = 12√2 ≈ 16.97 V. The unfiltered average values below use ideal diodes. Filtered estimates include approximately 0.7 V per conducting silicon diode and the small-ripple approximation.

| Circuit | Filter | Ripple frequency | V_DC (V) | V_RMS (V) | Approx. ripple V_r(pp) | Ripple factor | Output waveform |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| Half-wave | None | 50 Hz | 5.40 (ideal) | 8.49 (ideal) | — | 1.21 | Positive half-cycle pulses |
| Half-wave | 470 µF | 50 Hz | 15.93 (estimate) | 15.93 (estimate) | 0.68 V | 0.0123 (1.23%) | DC with line-frequency ripple |
| Bridge | None | 100 Hz | 10.80 (ideal) | 12.00 (ideal) | — | 0.482 | Both half-cycles appear positive |
| Bridge | 470 µF | 100 Hz | 15.41 (estimate) | 15.41 (estimate) | 0.33 V | 0.0061 (0.61%) | Smoother DC with smaller ripple |

The unfiltered values use ideal-diode equations. Filtered values are approximate calculations using a 0.7 V drop per conducting diode, capacitor discharge between peaks, and small-ripple assumptions. Treat this as a completed reference table; enter your Proteus readings in your lab notebook or replace the estimates if your submission specifically requires measured values.

The following tabulation and waveform screenshots are also from the [same example repository](https://github.com/aathish-16/EXP-4). They show that example's data and Proteus traces; they are references, not measurements from this report's simulation.

**Example half-wave rectifier tabulation**

![Example half-wave rectifier tabulation](https://github.com/user-attachments/assets/1f2d3714-2559-4c7a-8dc8-017d6166c000)

**Example full-wave bridge rectifier tabulation**

![Example full-wave bridge rectifier tabulation](https://github.com/user-attachments/assets/76648bcf-2147-424b-aba1-3595882a980f)

**Half-wave rectifier without filter: example waveforms**

![Example half-wave rectifier waveform without filter](https://github.com/user-attachments/assets/3a05324d-c71e-416c-9922-b15a0e5db7ca)

![Additional half-wave rectifier waveform without filter](https://github.com/user-attachments/assets/8e7fad7e-e142-4d26-876b-1d5b96034d1f)

**Half-wave rectifier with filter: example waveforms**

![Example half-wave rectifier waveform with filter](https://github.com/user-attachments/assets/dbe90499-41e9-469d-9f8b-d751cbd6de8a)

![Additional half-wave rectifier waveform with filter](https://github.com/user-attachments/assets/d326c0ac-edfa-4e99-b8ba-8f4aea99bfbc)

![Additional half-wave rectifier filtered waveform](https://github.com/user-attachments/assets/5485a3c4-857f-4136-ac94-da32f6ee9046)

**Bridge rectifier without filter: example waveforms**

![Example bridge rectifier waveform without filter](https://github.com/user-attachments/assets/97b83b2a-46bc-4760-80d5-d5e3f35fedc5)

![Additional bridge rectifier waveform without filter](https://github.com/user-attachments/assets/c267b501-244f-42dd-b132-767173a9168d)

**Bridge rectifier with filter: example waveforms**

![Example bridge rectifier waveform with filter](https://github.com/user-attachments/assets/05a976a9-69db-437f-b976-1daa16fde6d7)

![Additional bridge rectifier waveform with filter](https://github.com/user-attachments/assets/57168406-4e48-4342-a629-587335addbf7)

![Additional bridge rectifier filtered waveform](https://github.com/user-attachments/assets/2422341e-4073-416e-8c60-399a9c131f20)

## Example calculations

Peak secondary voltage:

```text
V_m = √2 × V_secondary = √2 × 12 = 16.97 V
```

Ideal half-wave average output:

```text
V_DC = V_m / π = 16.97 / π ≈ 5.40 V
```

Ideal bridge average output:

```text
V_DC = 2V_m / π = 2 × 16.97 / π ≈ 10.80 V
```

Approximate half-wave filtered ripple:

```text
V_r(pp) ≈ I_L / (f C)
        ≈ (15.93 / 1000) / (50 × 470 µF)
        ≈ 0.68 V
```

Approximate bridge filtered ripple, using two conducting diode drops:

```text
V_peak,out ≈ 16.97 − 2(0.7) = 15.57 V
V_r(pp) ≈ (15.41 / 1000) / (100 × 470 µF) ≈ 0.33 V
V_DC ≈ 15.57 − 0.33/2 ≈ 15.41 V
```

## Notes

- The filtered estimates use a simple capacitor-discharge model; diode, transformer, and capacitor non-idealities change actual simulator values.
- A bridge has two conducting diode drops in each half-cycle.
- At a 50 Hz input, the bridge ripple repeats at 100 Hz, so a given capacitor generally produces less ripple than in a half-wave circuit.
- The table values are theoretical references and estimates, not experimental readings; simulator models and assigned component values can change the results.

## Result

The ideal reference comparison predicts a higher average output for the bridge than for the half-wave circuit before filtering. Adding a capacitor reduces ripple, and the bridge produces ripple at twice the input frequency. Compare these predictions with the Proteus readings before writing the experimental conclusion.
