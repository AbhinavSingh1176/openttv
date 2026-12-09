# Dry run: the whole project, step by step

Written Nov 22, 2026, before anything is ordered. Each stage lists what you do, what you need in your hand, and what will go wrong. New parts found by the dry run are marked **NEW** and are in `bom.csv`.

The goal of the dry run: on test day, nothing stops you because a $3 part is missing.

---

## 0. Two decisions that block the Dec 6 order

These are coupled to the copper CAD, so they have to be settled before the drawing goes to PCBWay.

1. **Neck sensors: thermocouples, not thermistors.** Glass-bead thermistors don't fit a 1 mm hole. Bought (in cart): six Type K armored thermocouples with a 1.0 mm sheath and six MAX31856 boards (4 neck + 2 plate base). **So the four thermocouple holes in the copper become Ø1.2 mm** (a snug fit for a 1.0 mm probe, and easier to machine than Ø1.0). Same idea as the Villanova standard test vehicle: four thermocouples 6.35 mm apart.
2. **KSD301 mounting holes in the copper base.** The cutoff has to be bolted to the copper to work. Add two M3 tapped holes, 6 mm deep, on one side face of the base, away from the heater bores. Take the hole spacing from the KSD301 listing drawing (check it when the part arrives if the drawing is unclear, or order the copper with the holes left off and use a high-temperature clamp instead).

Also confirm with PCBWay that they can drill Ø1.2 × 12.7 mm in C110 copper. Copper is gummy and small drills break; Villanova had their holes made by EDM.

---

## 1. Parts arrive (Dec to Jan)

**Do:** check every part against `bom.csv`, photograph it, mark it arrived.

**Need:**
- Caliper and USB microscope (in cart) for the incoming checks below.
- **NEW** Feeler gauge set and a straight edge or a piece of float glass, to check the copper face and plate base for flatness.

**Checks:**
- Copper: neck 25.4 mm, hole positions, hole depth (a 0.9 mm drill bit or wire as a depth gauge), face flatness.
- Plate: pin diameters under the microscope at 10 or more places, pin heights, base flatness after machining (PCBWay promised 0.1 mm).
- Heaters: measure each one's resistance. Expect about 7.2 Ω. Reject any more than 5% off.
- Thermocouples: all read room temperature within 1 °C of each other before any calibration.

**Goes wrong:** pins come out fatter than drawn (tolerance 0.3 to 0.7 mm). Measure and record them; the CFD needs the as-built size.

---

## 2. Electronics on the bench, no water, no heat

**Do:** wire the microcontroller, all sensor boards and the logger. Get one CSV line per second with every channel.

**Need:**
- Microcontroller from VIM, USB cable, laptop.
- **NEW** Breadboard or perfboard, Dupont jumpers, screw-terminal breakout, header pins.
- **NEW** Soldering iron, solder, heat shrink, wire strippers (check what you already own).
- Pin budget: six MAX31856 + two MAX31865 boards share one SPI bus but need **8 chip-select pins**, plus I2C (INA260, ADS1115), one interrupt pin (flow), one SSR output, one fan PWM, one pump PWM. An ESP32 has enough; an Uno is tight.

**Goes wrong:**
- The YF-S401 pulse output at 5 V can damage a 3.3 V ESP32 pin. Use a pull-up to 3.3 V or a divider.
- The pressure sensor outputs 0.5 to 4.5 V. The purple ADS1115 you bought has a level translator, so run it at 5 V on the sensor side.
- Thermocouple readings jump around when the boards sit near the PSU or SSR. Keep the sensor wiring away from the heater wiring.

---

## 3. Power and safety chain, no water

This is the most dangerous stage, so it gets the most parts.

**The heater chain:** wall → GFCI → mains cord → switch → 24 V PSU → 15 A fuse → safety relay → SSR → INA260 → four heaters in parallel.

**Need:**
- 24 V 15 A or more PSU (genuine Mean Well LRS-450-24, about $40).
- **NEW** GFCI plug adapter ($15 to 20). The playbook had this as optional; with water on the same bench it is required.
- **NEW** 3-prong mains cord with fork or ring terminals, or a fused IEC inlet with switch ($8 to 12). The LRS terminals are exposed mains: **NEW** a cover or a small enclosure for the PSU.
- **NEW** 15 A blade fuses. Your fuse holder came with a 20 A fuse; 15 A protects the 16 AWG wire with margin and still passes the 13.3 A full-power draw.
- **NEW** 24 V, 40 A automotive (truck) relay with socket ($4 to 6). See below.
- **NEW** Emergency-stop button or a big latching switch ($5 to 8), wired into the relay coil.
- **NEW** Crimper and ferrules or fork terminals for the PSU screw terminals.
- Multimeter (reuse from VIM).

**Why the relay:** bimetal cutoffs like the KSD301 are rated for AC. Breaking 13 A of DC can arc and weld the contacts shut. So the KSD301 and the E-stop go in series with the relay's coil, and the relay (which is built to switch DC) breaks the heater current. This also covers the most common SSR failure: an SSR that fails shorted stays on forever, and only the relay can then cut the heaters.

**Do, in this order:**
1. Measure insulation resistance and continuity with the multimeter before any power.
2. Power the PSU alone. Check 24 V.
3. Heaters **out of the copper**, lying on a ceramic tile, at 10% duty for 10 seconds. Check INA260 reads about 13 A when on.
4. Test every interlock: pull the KSD301 wire, press the E-stop, kill the logger. The heaters must go off each time.
5. Only then put heaters in the block.

**Goes wrong:**
- **The block heats fast when dry.** The copper (about 0.88 kg) holds about 340 J/K. At full power (320 W) and no cooling it climbs about 1 °C per second, so 140 °C in 2 minutes. Never run the heaters in the block without flow, except the heat-loss test in stage 6 at low power.
- The SSR drops about 1 to 1.5 V when on, so it dissipates up to 20 W. It needs the heatsink (in cart).
- Power reading under PWM: the INA260 sees 0 A or 13 A, never the average. Use an SSR period of 1 to 2 seconds and average P = V·I over whole periods (30 s windows). The copper's time constant (around 100 s) smooths the temperature.
- **Heat in the heater leads.** About 1 to 1.5% of the electrical power heats the 1 m leads, much of it outside the insulation. Hoang's R uses electrical power, so shorten the leads to 30 cm or less, or measure the voltage at the heater terminals instead of at the INA260.

---

## 4. Water loop, commissioning block, no heat

**Loop order:** reservoir → pump → filter → flow meter → inlet PT100 → pressure tap → cold plate → pressure tap → mixing section → outlet PT100 → throttle valve → radiator → reservoir.

**Need:**
- Pump: **a DDC**, not a D5. Hoang saw 21 to 28 kPa across the plate at 2 L/min; with tubing, filter and flow meter the loop needs roughly 40 kPa or more at 2 L/min. A DDC 18 W reaches about 50 kPa at zero flow; a D5 about 38 kPa, which is not enough. Check the curve of the exact pump you buy.
- Radiator, fan, reservoir, tubing, barbs, tees, throttle valve, inline filter (already planned).
- Cheap aluminum CPU water block for commissioning (planned).
- **NEW** Barb reducers. The YF-S401 has small barbs (about 6 to 7 mm); your tubing is 10 mm.
- **NEW** Two G1/4 tees plus two G1/4 plugs, drilled to the PT100 probe diameter and sealed with epoxy, to hold the probes in the flow. The Realpoy probe is a plain stainless tube with no thread.
- **NEW** Pressure-tap fittings: two more G1/4 tees, small-bore tubing to the sensor, and **NEW** two small bleed valves (one on each sensor line).
- **NEW** Hose clamps or zip ties for every barb.
- **NEW** Drain valve at the low point, and a funnel.
- **NEW** Drip tray or a shallow storage bin under the whole loop.
- **NEW** A board (plywood or aluminum) to mount everything on, with the electronics on a raised shelf away from the water.
- Coolant: distilled water plus inhibitor (planned). Note below.

**Do:**
1. Fill with the pump off. Keep the reservoir **above** the pump inlet so it self-primes. A DDC must never run dry.
2. Run the pump at full speed and tilt the loop until no more bubbles come out.
3. Leak test 30 minutes with paper towels under every joint, electronics unplugged.
4. Pressure tare: replace the plate with a straight coupler, sweep the flows, record the loop's own drop.
5. Calibrate the flow meter (stage 5).

**Goes wrong:**
- **The YF-S401 has a small bore.** It may eat a big share of the pump's pressure at 2 L/min. Measure its drop during the tare. If the loop can't reach 2 L/min, move to a larger-bore meter or a stronger pump.
- **Galvanic corrosion.** The plate is aluminum. PC radiators are usually copper and brass. Copper and aluminum in the same water corrode the aluminum. Either choose an aluminum radiator, or use a proper inhibitor (or both). The copper test block is not wetted, so it is not part of this problem.
- **The outlet temperature isn't mixed.** Water leaves the plate through two slits at different temperatures. Put two elbows or a short coil between the plate and the outlet PT100 so the probe reads the mixed temperature.
- The DDC's slowest PWM speed is still too much flow for 0.375 L/min. The throttle valve sets the low flows.

---

## 5. Calibration

**Need:**
- **NEW** Insulated cup or small cooler, crushed ice, distilled water (ice point).
- A warm stable bath for 45 and 60 °C. The loop itself works: put all probes in the reservoir with the pump stirring and the radiator fan off, warm it with the heaters through the commissioning block, and let it settle.
- Kitchen scale and a container for the flow meter (collect water for 60 s at six or more flows).
- **NEW** About 2 m of clear vinyl tube and a tape measure for the water manometer. A 2 m column only reaches about 20 kPa, so use it for the low and middle of the range and check the top end against the sensor's datasheet.
- One PT100 as the master. Check it at the ice point; that is your only absolute reference unless you buy a calibrated thermometer.

**Goes wrong:**
- Each MAX31856 has its own cold-junction sensor. Keep all six boards next to each other, away from the PSU and SSR, so their cold junctions sit at the same temperature, and calibrate each channel against the master in the baths.
- Hall flow meters are not linear below about 0.5 L/min. Take extra points at low flow.

---

## 6. Test vehicle assembled, first heat

**Need:**
- Insulation board, PTFE spacers (planned). **NEW** N95 mask and gloves for cutting ceramic-fiber or calcium-silicate board; the dust irritates lungs and skin.
- Heater bore compound: any thermal paste. Fill the bores so the heaters don't run in an air gap.
- **NEW** Kapton tape (high-temperature) to hold thermocouples and leads.
- **NEW** Thermal epoxy for the two plate-base thermocouples in the 0.76 mm grooves (Arctic Silver Thermal Adhesive or similar). Sand flush afterwards so the base stays flat.
- **NEW** Two fine-wire thermocouples for the plate grooves: 36 to 30 AWG (0.13 to 0.25 mm) welded-bead Type T or K. A 0.5 mm probe is too fat for a 0.76 mm groove once the epoxy is in. Villanova used 0.08 mm wire in 0.53 mm grooves.
- Lapping: float glass plus 600 and 1000 grit wet-and-dry paper (planned) for the copper face.

**Do: the heat-loss calibration (Hoang never reported this; you can).**
1. Insulate the copper face too (no plate, no water).
2. Run 10, 20 and 30 W. Wait for steady state (could take over an hour; the insulation is slow).
3. At steady state all electrical power is leaking through the insulation. Loss coefficient = P / (T_block − T_room), in W/K.
4. During real runs, subtract that loss. At 150 W it should be 1 to 2%.

This is the one run where the block heats with no water, so keep the power low and the interlock armed.

---

## 7. Clamp

**Need:**
- Aluminum plate, threaded rods, springs, shoulder bolts (planned).
- **NEW** A way to measure clamp force. Cheapest: a bathroom scale. 15 to 50 psi on the 25.4 × 25.4 mm face (1 in²) is 15 to 50 lbf, which is 7 to 23 kg on the scale. Better: a 50 kg load cell with an HX711 board ($5 to 8) that stays in the rig.
- Characterize each spring: force vs compression, like Villanova did (their springs were about 10.2 kN/m).
- **NEW** A printed locating frame on top of the insulation box so the plate lands centered on the neck every remount.

**Goes wrong:** all the clamp force passes through the manifold. A soft or hot manifold creeps under load and the force drops during a run. That's the next section.

---

## 8. Reference plate and manifold

**Need:**
- The plate (PCBWay).
- **The manifold is not designed yet.** It needs CAD before the first wet test of the real plate. Hoang's was ABS.
- **NEW** A gasket between the manifold and the plate's top rim: 0.5 to 1 mm silicone sheet, or an O-ring cord in a groove. The plate's top is as-printed (Ra 6 to 7 µm, flatness 0.3 to 0.6 mm), so the seal must be soft enough to fill that.
- Manifold material: standard resin softens around 50 °C, which is too close to your plate temperature under clamp load. Use ABS or ASA (FDM, sealed with epoxy) or a high-temperature resin. **Option:** ask Evan whether PCBWay can print the manifold on the same sponsored order.
- If the inlet is a tapped thread in the manifold: **NEW** a G1/4 (BSPP) tap. Or glue in a barb.

**Goes wrong:**
- Pin tips that don't touch the manifold let water bypass over the top of the pins: lower pressure drop and higher R than Hoang. Measure pin heights and plan a way to check contact (pressure-sensitive paper, or a thin paste print on the manifold).
- A bubble trapped in the plate shows as a jumpy pressure reading and a creeping face temperature. Fill with the outlet highest.

---

## 9. The test matrix

**Warm-up time is the hidden cost.** Heating 5 L of water from 22 to 36 °C takes about 30 minutes at 150 W and about 90 minutes at 50 W. Two fixes:
- Use a 1.5 to 2 L reservoir instead of 5 L.
- Pre-fill with water at about the test temperature, mixed from a kettle and the tap, checked with the master PT100.

**Per run:** paste, clamp, fill, bleed, warm up, then for each flow and power wait for steady state (all temperatures changing less than 0.1 °C over 5 minutes), log 2 minutes, step.

**Energy balance check every point:** water temperature rise = P / (ṁ c_p). At 150 W and 1 L/min it's about 2.2 °C; at 2 L/min about 1.1 °C; at 50 W and 2 L/min only about 0.36 °C. Your PT100 pair calibrated to ±0.05 °C gives a few percent at high power, worse at low power. That's fine as a check, not as the main power measurement.

**Neck gradient at 150 W:** about 3.8 °C between adjacent thermocouples (k = 390 W/m·K, 25.4 mm neck). Calibrated thermocouples at ±0.1 to 0.2 °C give the slope to a few percent.

**Remount consumables:**
- **NEW** 0.001 g jewelry scale for the paste mass ($10 to 15).
- **NEW** 99% isopropyl alcohol, lint-free wipes, nitrile gloves, a plastic spreader or old card.
- Kryonaut plus a second paste (planned).

**Time budget:** one full remount (clean, paste, clamp, fill, warm-up, 4 flows × 3 powers) is about 3 to 4 hours. Three remounts of the main matrix is three evenings, not one.

---

## 10. Tools to check you own (not bought for the project)

Drill and bits, M3 and M4 taps, hacksaw, files, deburring tool, tube cutter or sharp knife, safety glasses, adjustable wrench, Allen keys, a heat-resistant tile or board under the test vehicle, a fire extinguisher or at least a clear plan to cut power. Never leave the rig powered and unattended.

---

## References for the rig

- OCP Cold Plate Test Specification v1.0.0 (effective Sept 3, 2026): 45 ± 2 °C inlet, at least six flows from 25 to 150% of rated, tare with the plate removed, R = (T_sink − T_inlet)/P. Cite this version in the report.
- Martinez, Caceres, Ortega, J. Electronic Packaging 146 (2024): the Villanova standard thermal test vehicle. Closest published rig to yours (copper, four thermocouples 6.35 mm apart, spring clamp, grooved surface thermocouples). Free PDF through NSF.
- Ortega et al., InterPACK 2023 (IPACK2023-113883): same group, loop schematic and test section photo.
