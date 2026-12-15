# LED Chaser PCB (555 + 4017)
 
A 10-LED chaser on a two-layer PCB, designed in Altium Designer as Day 1-14 of my
#100DaysOfPCBDesign challenge. A 555 timer provides the clock, a CD74HC4017 decade
counter steps through the LEDs, and one shared resistor limits the LED current
(only one LED is on at a time).
 
> **Status: designed and DRC-clean, not manufactured, not tested on hardware.**
> The Altium design rule check reports 0 violations (run on 2026-12-15). The Gerber files
> have not yet been checked in an independent viewer, and no board has been built.
 
![PCB layout](docs/pcb-layout.png)
 
## Schematic
 
![Schematic](docs/schematic.png)
 
## Simulation (Falstad)
 
![Falstad simulation of the 555 and ring counter](docs/simulation.png)
 
## How it works
 
| Block | Part | Job |
|---|---|---|
| Clock | NE555P (U1), astable | Produces a steady pulse train; R1, pot R2 and C1 set the speed |
| Counter | CD74HC4017M96 (U2) | Moves a single "on" output one step per clock pulse (Q0 to Q9) |
| Display | LED1 to LED10, R4 | One LED lit at a time; R4 is shared |
| Power | J1 (2-pin header) | Intended supply: 5 V (check both datasheets before using anything higher) |
 
Simulated behaviour: I checked the 555 + ring-counter idea in the Falstad circuit simulator
(the light steps through the outputs). The simulation uses idealised chips, so it does not
check logic levels or output current limits.
 
## Repository layout
 
```
hardware/       Altium source: LED_chaser.PrjPcb, LED_CHASER.SchDoc, LED CHASER.PcbDoc, LED_Schlib.SchLib
fabrication/    Gerber + drill files, BOM
docs/           Schematic PDF, PCB screenshots, simulation screenshot
```
 
Open `hardware/LED_chaser.PrjPcb` in Altium Designer (built with version 26.8.1).
 
## Design notes
 
- Two layers, all components on the top side, board about 57 mm x 59 mm.
- Track width rule: 0.25 mm minimum, 0.3 mm preferred, 1 mm maximum; VCC/GND nets fixed at 0.254 mm; clearance 0.25 mm.
- Ground pour on both layers.
 
## Known issues / not done yet
 
Edit this list as you fix things.
 
- [ ] No dedicated 100 nF decoupling capacitor next to U1 or U2.
- [ ] No small resistor in series with the speed pot R2 (turning the pot to its end stop makes the timing resistance very small).
- [ ] C2 (555 control-pin bypass) is 10 uF; 10 nF is the usual value.
- [ ] LED numbering vs physical order on the board has not been verified, so the light may jump around the ring instead of circling.
- [ ] NE555 output-high level vs the HC4017 clock input threshold at 5 V is marginal (check both datasheets); a CMOS 555 in the same DIP-8 footprint is a possible fix.
- [ ] Gerbers not yet verified in an independent viewer.
- [ ] Never manufactured or tested.
 
## What I learned
 
See the challenge posts on LinkedIn (#100DaysOfPCBDesign). Main lessons: check design rules
before routing (a too-narrow width rule flagged dozens of "errors"), remove leftover tracks
after moving parts, and simulate before trusting a tutorial circuit.
 
## License
 
Choose one before publishing (for example CERN-OHL-P for hardware, or MIT). I have not picked one for you.
 
