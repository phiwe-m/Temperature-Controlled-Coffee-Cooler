# Temperature-Controlled Coffee Cooler

Analog Circuit Design | Multisim | Hardware Prototyping | PCB Development

## Project Overview

Designed and implemented an analog temperature-controlled cooling system that automatically activates a DC fan when the sensed temperature exceeds a predetermined threshold and illuminates an LED when the cooling process is complete.

The motivation behind this project was to reduce the time required for coffee to reach a comfortable drinking temperature without allowing it to cool excessively.

The project demonstrates the electronic design process, from theoretical calculations and component selection to circuit simulation, hardware validation, troubleshooting, and subsequent PCB development.

## Design Requirements

- Detect temperature changes using an NTC thermistor.
- Activate a DC fan above the target temperature.
- Automatically deactivate the fan as the temperature decreases.
- Provide a visual indication when cooling is complete.
- Maintain stable switching near the threshold.
- Protect switching components against inductive voltage transients.

The selected design temperature was 110°F (43.3°C).

## System Architecture

Temperature → NTC thermistor → Voltage divider → Comparator → MOSFET → DC fan

A separate comparator controls the LED indicator.

## Component Selection

| Component | Function |
|---|---|
| 10 kΩ NTC thermistor | Temperature sensing |
| LM324 | Analog voltage comparison |
| IRF520 N-channel MOSFET | Motor switching |
| 1N4007 diode | Inductive transient protection |
| DC motor and fan | Cooling mechanism |
| Blue LED | Cooling completion indicator |
| Resistors | Voltage dividers, reference voltages and hysteresis |
| Capacitor | Power supply stabilization |

## Circuit Design and Simulation

The circuit was designed and simulated in Multisim before physical implementation.

A thermistor-based voltage divider converts temperature-dependent resistance changes into a measurable voltage. Comparator circuits evaluate this voltage against predetermined reference voltages to control the motor and LED.

A variable voltage source was used during simulation to represent the thermistor's changing output voltage.

*The Multisim schematic is included in the [project report](coffee-cooler-report.pdf).*

## PWM Investigation

A PWM control stage was investigated using a comparator and a 1 kHz triangular waveform to achieve gradual motor speed control.

*The simulated PWM waveform is included in the [project report](coffee-cooler-report.pdf).*

Although PWM generation was demonstrated in simulation, the physical motor did not exhibit the intended gradual speed variation. Consequently, temperature-dependent ON/OFF switching remained the primary demonstrated functionality.

## Hardware Implementation

The circuit was assembled and tested incrementally:

1. Implemented the temperature-dependent motor switching circuit.
2. Tested the motor response to changes in thermistor resistance.
3. Implemented the LED indicator circuit.
4. Integrated the individual subsystems.
5. Investigated and resolved switching instability.

![Hardware prototype](Untitled_Message/IMG_0410.jpeg)

![Two-breadboard assembly](Untitled_Message/IMG_0411.jpeg)

## Engineering Challenges and Troubleshooting

### Transistor overheating

The initial BJT-based motor switching stage experienced overheating during testing.

The BJT was replaced with an IRF520 N-channel MOSFET to better accommodate the motor's current requirements.

### Comparator output chatter

Unstable switching was observed near the temperature threshold.

Positive feedback was introduced to establish hysteresis. Subsequent testing demonstrated more stable motor and LED transitions.

### Power supply stability

A capacitor was added to the power rail to improve supply stability during switching.

### PCB layout optimization

During subsequent PCB development, the initial component placement resulted in inefficient routing and excessive vias.

I reconsidered component placement and rerouted the board multiple times to achieve a more compact layout. This reinforced the importance of planning component placement before routing.

## Experimental Results

Bench testing demonstrated:

- Automatic fan activation when the thermistor was exposed to heat.
- Automatic fan deactivation as the thermistor cooled.
- LED activation indicating completion of the cooling cycle.
- Improved switching stability following the introduction of hysteresis.

Testing demonstrated temperature-dependent switching functionality. Precise temperature regulation and actual coffee cooling performance were not quantitatively validated.

## Future Improvements

- Calibrate the switching threshold using a controlled temperature source.
- Evaluate motor startup and steady-state current requirements.
- Improve reference voltage accuracy using tighter-tolerance resistors.
- Refine PWM-based motor speed control.
- Manufacture and validate the PCB implementation.

## Tools and Engineering Skills

- Multisim
- Analog circuit design
- PCB layout and routing
- Component selection and datasheet interpretation
- Comparator circuits and hysteresis
- MOSFET switching
- Oscilloscope and multimeter measurements
- Hardware prototyping and troubleshooting

## Documentation

The original laboratory report contains theoretical calculations, simulation results, experimental procedures, and engineering observations.

[Project Report](coffee-cooler-report.pdf)

## References

- Handson Technology — NTC 10 kΩ 3950 Temperature Probe Datasheet.
- CircuitDigest — Temperature Controlled DC Fan Using Thermistor, 2017.
