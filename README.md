# EXPERIMENT NO. 4 – HALF-WAVE AND FULL-WAVE BRIDGE RECTIFIERS

| **Student Name** | Anish K |
|:---|:---|
| **Register Number** | 26019032 |
| **Date** | 27/11/26 |
| **Batch / Section** | 26ODJ088 |

---

## AIM

To study the operation of half-wave and full-wave bridge rectifiers, with and without a filter, and observe their input and output waveforms using Proteus simulation.

## COMPONENTS AND EQUIPMENT REQUIRED

| S. No. | Components / Equipment |
|:---:|:---|
| 1 | Diodes |
| 2 | Load resistor |
| 3 | Capacitors (filter) |
| 4 | Step-down transformer |
| 5 | Voltmeter |
| 6 | Ammeter |
| 7 | Breadboard |
| 8 | CRO / Oscilloscope |
| 9 | Connecting wires |
| 10 | Proteus Design Suite |

## THEORY

A rectifier is an electronic circuit that converts alternating current (AC) into pulsating direct current (DC). It uses diodes, which allow current to flow mainly in one direction. The two rectifier circuits studied in this experiment are the half-wave rectifier and the full-wave bridge rectifier.

### Half-wave rectifier

A half-wave rectifier uses a single diode. During one half-cycle of the transformer secondary voltage, the diode is forward biased and current flows through the load. During the opposite half-cycle, the diode is reverse biased and blocks current. Therefore, only one half of the AC input appears across the load as a pulsating DC output.

For an ideal half-wave rectifier, where (V_m) and (I_m) are the peak output voltage and peak load current:

- RMS output voltage: **Vrms = Vm / 2**
- Average output voltage: **Vdc = Vm / π**

### Full-wave bridge rectifier

A full-wave bridge rectifier uses four diodes connected in a bridge arrangement. In the positive half-cycle, one pair of diodes conducts; in the negative half-cycle, the other pair conducts. The current through the load therefore flows in the same direction during both half-cycles. This produces a pulsating DC output with twice the ripple frequency of the AC supply.

For an ideal full-wave rectifier:

- RMS output voltage: **Vrms = Vm / √2**
- Average output voltage: **Vdc = 2Vm / π**

In a practical bridge circuit, two diodes conduct at a time, so the output peak is reduced by the forward voltage drops of those diodes.

### Filters

The output of a rectifier contains a DC component as well as an unwanted AC variation called ripple. A filter is connected across the load to reduce this ripple. A capacitor filter is commonly used for this purpose.

The capacitor charges when the rectifier output rises and supplies current to the load as the rectifier output falls. This helps keep the load voltage more nearly constant. A larger capacitance generally reduces ripple, for the same load and supply conditions.

## PROCEDURE

1. Check the components and connect the half-wave rectifier circuit without a filter.
2. Apply the AC supply through the step-down transformer.
3. Observe the transformer secondary voltage and the rectifier output voltage using the oscilloscope.
4. Connect a capacitor across the load resistor and observe the change in the output waveform.
5. Repeat the observations for the full-wave bridge rectifier, first without a filter and then with a capacitor filter.
6. Build and simulate the circuits in Proteus and record the required observations.

## CIRCUIT DIAGRAMS

The circuit, waveform, and tabulation screenshots below are embedded from the [provided EXP-4 example repository](https://github.com/aathish-16/EXP-4). They are reference images from that example, not screenshots or measurements from this report's own Proteus run.

### Half-wave rectifier without filter

![Half-wave rectifier circuit without filter](https://github.com/user-attachments/assets/a92c8e72-2cac-46ce-a1f5-6027e8a36c94)

### Half-wave rectifier with filter

![Half-wave rectifier circuit with filter](https://github.com/user-attachments/assets/d563b73d-4129-4538-8a70-5ab8f8f0a607)

### Full-wave bridge rectifier without filter

![Full-wave bridge rectifier circuit without filter](https://github.com/user-attachments/assets/625b2c34-09fd-484f-ad30-4018cfbcaf2c)

### Full-wave bridge rectifier with filter

![Full-wave bridge rectifier circuit with filter](https://github.com/user-attachments/assets/18e06425-d746-4674-bef8-76edcc81e203)

## SIMULATION AND WAVEFORMS USING PROTEUS

The following waveform images are included as examples from the linked repository. Use your own Proteus captures if your submission requires evidence of your run.

### Half-wave rectifier

**Without filter:**

![Half-wave rectifier waveform without filter](https://github.com/user-attachments/assets/3a05324d-c71e-416c-9922-b15a0e5db7ca)

![Additional half-wave rectifier waveform without filter](https://github.com/user-attachments/assets/8e7fad7e-e142-4d26-876b-1d5b96034d1f)

**With filter:**

![Half-wave rectifier waveform with filter](https://github.com/user-attachments/assets/dbe90499-41e9-469d-9f8b-d751cbd6de8a)

![Additional half-wave rectifier waveform with filter](https://github.com/user-attachments/assets/d326c0ac-edfa-4e99-b8ba-8f4aea99bfbc)

![Additional filtered half-wave rectifier waveform](https://github.com/user-attachments/assets/5485a3c4-857f-4136-ac94-da32f6ee9046)

### Full-wave bridge rectifier

**Without filter:**

![Bridge rectifier waveform without filter](https://github.com/user-attachments/assets/97b83b2a-46bc-4760-80d5-d5e3f35fedc5)

![Additional bridge rectifier waveform without filter](https://github.com/user-attachments/assets/c267b501-244f-42dd-b132-767173a9168d)

**With filter:**

![Bridge rectifier waveform with filter](https://github.com/user-attachments/assets/05a976a9-69db-437f-b976-1daa16fde6d7)

![Additional bridge rectifier waveform with filter](https://github.com/user-attachments/assets/57168406-4e48-4342-a629-587335addbf7)

![Additional filtered bridge rectifier waveform](https://github.com/user-attachments/assets/2422341e-4073-416e-8c60-399a9c131f20)

## TABULATION

### Observation table

![Half-wave rectifier observation table from the example](https://github.com/user-attachments/assets/1f2d3714-2559-4c7a-8dc8-017d6166c000)

![Full-wave bridge rectifier observation table from the example](https://github.com/user-attachments/assets/76648bcf-2147-424b-aba1-3595882a980f)

## FORMULAE

Let:
- (V_m) = peak output voltage
- (I_m) = peak load current
- (R_L) = load resistance
- (f) = supply frequency
- (C) = filter capacitance
- (V_{NL}) = no-load output voltage
- (V_{FL}) = full-load output voltage

### A. Half-wave rectifier

- Average (DC) voltage: **Vdc = Vm / π**
- Average (DC) current: **Idc = Im / π**
- RMS voltage: **Vrms = Vm / 2**
- RMS current: **Irms = Im / 2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] ≈ 1.21**
- Rectification efficiency (ideal): **η ≈ 40.6%**
- Form factor: **FF = Vrms / Vdc ≈ 1.57**
- Peak factor: **PF = Vm / Vrms = 2**
- Peak inverse voltage: **PIV = Vm**

### B. Full-wave bridge rectifier

- Average (DC) voltage: **Vdc = 2Vm / π**
- Average (DC) current: **Idc = 2Im / π**
- RMS voltage: **Vrms = Vm / √2**
- RMS current: **Irms = Im / √2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] ≈ 0.482**
- Rectification efficiency (ideal): **η ≈ 81.2%**
- Form factor: **FF = Vrms / Vdc ≈ 1.11**
- Peak factor: **PF = Vm / Vrms = √2 ≈ 1.414**
- Peak inverse voltage per diode: **PIV = Vm** (ideal bridge)

### C. Approximate ripple factor with a capacitor filter

- Half-wave rectifier: **γ ≈ 1 / (2√3 f C RL)**
- Full-wave bridge rectifier: **γ ≈ 1 / (4√3 f C RL)**

### D. Voltage regulation

**% Regulation = [(VNL − VFL) / VFL] × 100**

## RESULT

The operation of the half-wave and full-wave bridge rectifiers, with and without a capacitor filter, was studied. The input and output waveforms are to be observed and recorded from the experiment and Proteus simulation.
