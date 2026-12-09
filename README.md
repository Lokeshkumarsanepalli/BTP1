# BTP1 - Scan chain reordering for Power minimisation

Why test power is higher ?
- Test efficiency correlates with toggle rate.
- In test mode, switching activity of all nodes is often several times higher than during normal operation.
- DFT circuitry designed to reduce test complexity is often idle during normal operation, but might be intensively used in test mode.

A good amount of power is consumed when test patterns and responses are shifted through the scan chain
* Ripples cause lot of transitions in the circuit inputs which in turn creates transitions in the circuit gates
* Two solutions: 1. Scan flip-flop ordering (this project)
                 2. Test vector ordering (future)

  <img width="2194" height="1292" alt="image" src="https://github.com/user-attachments/assets/ee660a18-1cb7-4502-9cf7-426fafd6754d" />


















