# Coaxial TDR example

This example simulates a [time-domain reflectometry (TDR)](https://en.wikipedia.org/wiki/Time-domain_reflectometer) measurement on a 50 Ω coaxial cable. A 50 Ω port is used to excite on one side, and three cases are simulated on the other side: 1) open, 2) shorted and 3) matched. A step-function voltage is applied to the input.

## Running the example with Python

The example can be run with Python:

```bash
python coaxial_tdr.py
```

This should execute three simulations with *palace* and then produce plots for the voltage, the current, impedance, and energy stored in the electric and magnetic fields as a function of time comparing the three cases.
