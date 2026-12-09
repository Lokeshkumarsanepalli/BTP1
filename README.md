# BTP1 - Scan chain reordering for Power minimisation

Why test power is higher ?
- Test
- 
• Test efficiency correlates with toggle rate.
• In test mode, switching activity of all nodes is often several times higher than during normal operation.
• DFT circuitry designed to reduce test complexity is often idle during normal operation, but might be intensively used in test mode.

A good amount of power is consumed when test patterns and responses are shifted through the scan chain
• Ripples cause lot of transitions in the circuit inputs which in turn creates transitions in the circuit gates
• Two solutions:– Scan flip-flop ordering (this project)
                - Test vector ordering (future)


















