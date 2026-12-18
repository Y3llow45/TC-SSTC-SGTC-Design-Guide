# Tesla Coil Build Guide

<img width="500px" height="500px" alt="unnamed" src="https://github.com/user-attachments/assets/609acf69-fad7-4179-8c92-6dba36bac857" /><img width="333px" height="500px" alt="Tesla3" src="https://github.com/user-attachments/assets/a86c80f4-a011-4549-9ea9-549d0b98234e" />

## Steps

1. **Safety First! Read everything! It's interesting!**

2. **Learn how Tesla coils work and what resonates!**

3. **Guide roadmap (Slayer Exciter → SGTC → SSTC → VTTC → DRSSTC → QCWDRSSTC → power a city wirelessly)**

4. **Tune it, troubleshoot it, see what changes!**

5. **Take pics and videos to impress your date!**

## ⚠️ Safety First

**Tesla coils can kill you.** Even a small coil with a low-voltage input produces high voltage at the secondary. Keep your hands away while it’s powered. Arcs can burn you without direct contact with the coil.

<img width="1393" height="783" alt="safety" src="https://github.com/user-attachments/assets/bda9af59-935f-4003-8ce2-de76c14dfd69" />

Safety illustration by @DiodeGoneWild.

- **Unplugging is only the first step.** Capacitors can hold a dangerous charge after power is removed. Mains and high-voltage work requires a qualified person to handle stored energy safely and verify that the circuit is de-energized with suitably rated test equipment before touching it. Treat protective gear as one part of that procedure. [Electrical work practices](https://www.osha.gov/laws-regs/regulations/standardnumber/1910/1910.333)
- **Watch the scope ground clip.** A standard bench oscilloscope’s probe ground is tied to protective earth. Clipping it to a live node on a non-isolated circuit can create a short. Keep the scope’s protective earth intact and leave mains measurements to someone qualified with properly rated equipment. [Tektronix measurement guide](https://www.tek.com/en/datasheet/floating-measurements-selection-guide)
- **Protective earth and the RF return have different jobs.** Keep protective earth intact wherever the equipment requires it. The RF return is part of the coil’s design.
- Keep people with implanted medical devices away from an operating coil. Keep bystanders and flammables clear, ventilate the area, and use eye and hearing protection as appropriate.
- Check extinguisher markings for suitability around energized electrical equipment. US Class C covers energized electrical equipment. In the European classification, Class C is for flammable gases. [US Fire Administration](https://www.usfa.fema.gov/prevention/home-fires/prepare-for-fire/fire-extinguishers/) · [European fire classes](https://www.gov.uk/government/publications/fire-safety-risk-assessment-offices-and-shops/fire-safety-risk-assessment-offices-and-shops-accessible)

If you’re just starting, stick to the small Slayer Exciter with an isolated, current-limited low-voltage DC supply. Leave mains builds to people qualified to work on them.

## Types of Tesla Coils

| Type | How it drives the primary | Difficulty | Best for |
|---|---|---:|---|
| Slayer Exciter | Single-transistor feedback oscillator | 2/10 | A first low-power demo |
| Spark Gap Tesla Coil (SGTC) | Spark gap switches a tuned primary tank | 4/10 | Loud, branching arcs |
| Solid-State Tesla Coil (SSTC) | MOSFETs or IGBTs switch the primary electronically | 6/10 | Electronic pulse control |
| Vacuum Tube Tesla Coil (VTTC) | Vacuum tube oscillator | 7/10 | Tube builds and smooth streamers |
| Dual Resonant Solid-State Tesla Coil (DRSSTC) | Solid-state driver with a tuned primary tank | 10/10 | Long arcs |
| Quasi-Continuous Wave DRSSTC (QCWDRSSTC) | DRSSTC variant with ramped drive | 10/10 | Long, straight streamers |

Difficulty is my rough rating based on electronics knowledge, tuning effort and component cost. Musical and continuous-wave (CW) operation are modes you’ll see on some of these designs.

## Detailed Breakdown

**Spark Gap Tesla Coil (SGTC)**  
The gap fires once the primary capacitor charges far enough. These are loud, make plenty of ozone, and often need a bulky high-voltage transformer. Check out the rotary-gap builds if you like the old-school stuff.

<table>
  <tr>
    <td><img width="100%" height="300" alt="ezgif-40f1b95a1692ee23" src="https://github.com/user-attachments/assets/e9c60fc7-b0d4-4c0d-aa31-2f0c4246926c" />@Styropyro</td>
    <td><img width="400" height="300" alt="tesla501" src="https://github.com/user-attachments/assets/d9b474a2-50cd-4836-959e-4d56150e5a03" />@DiodeGoneWild</td>
  </tr>
</table>

**Solid-State Tesla Coil (SSTC)**  
You can control the pulses electronically. Gate drive and protection are where the extra work goes. Class-E is one approach to cutting switching losses.

<table>
  <tr>
    <td><img width="720" height="960" alt="wIMG_0393" src="https://github.com/user-attachments/assets/72352349-84f9-47c6-892b-f833b801d441" />Gao Guangyan</td>
    <td><img width="1105" height="989" alt="1814249525702" src="https://github.com/user-attachments/assets/c650c580-a4b2-4130-9abc-e5455683a2cc" />PCBWay</td>
  </tr>
</table>

**Dual Resonant Solid-State Tesla Coil (DRSSTC)**  
The resonant primary can build up very high peak current during a burst. That’s why tuning and overcurrent protection matter so much on these.

<table>
  <tr>
    <td><img width="1422" height="800" alt="09nov2013_drsstc2_2" src="https://github.com/user-attachments/assets/32b96d58-b964-4273-9729-4f21539f1954" />Gao Guangyan</td>
  </tr>
</table>

**Quasi-Continuous Wave DRSSTC (QCWDRSSTC)**  
Here the drive comes up gradually during the burst. The ramp control is extra work, but it gives those long, sword-like streamers.

<table>
  <tr>
    <td><img width="1520" height="1080" alt="123" src="https://github.com/user-attachments/assets/a3dcc196-14b0-430e-a9aa-b3035cf2479e" />@jmartis2 - btw this guy makes super cool videos</td>
    <td><img width="1520" height="1080" alt="124" src="https://github.com/user-attachments/assets/0a376099-dba3-4147-ae2b-6d9ee3d0cf50" />@Magneticitist | Most QCW look like this</td>
  </tr>
</table>

**Vacuum Tube Tesla Coil (VTTC)**  
Often a Class-C oscillator with a tube such as an 811A or 833A. The tube needs a filament supply and puts out a lot of heat. The smooth streamers are the fun part.

<table>
  <tr>
    <td><img width="510" height="383" alt="nahlad2_vttc11" src="https://github.com/user-attachments/assets/23fd5474-8fa4-489d-a5e0-fb1f03d2b932" />Jakub Tejiščák</td>
    <td><img width="510" height="383" alt="nahlad2_vttc14" src="https://github.com/user-attachments/assets/94121b07-9c4a-4488-bcf6-4bd56d206986" />Jakub Tejiščák</td>
  </tr>
</table>

**Musical and continuous-wave operation**  
A musical coil times its bursts with a signal such as MIDI, so the discharge produces audible notes. True CW operation runs without an interrupter. You get a steady, flame-like discharge and more continuous heating to deal with.

<table>
  <tr>
    <td><img width="800" height="600" alt="sstc4_01" src="https://github.com/user-attachments/assets/82203d0f-fa23-4239-a4d6-e01f3ed77974" />danyk.cz</td>
    <td><img width="922" height="691" alt="sstc234" src="https://github.com/user-attachments/assets/dc06e8c6-c0cd-40b0-9b99-4544a6f73b02" />stirlingkit.com</td>
  </tr>
</table>

**Slayer Exciter**  
Small enough for a bench demo. Try lighting a fluorescent tube nearby and see how the response changes with distance.

<table>
  <tr>
    <td><img width="60%" height="888" alt="MusicalKit_build" src="https://github.com/user-attachments/assets/7501a599-45b6-4e6f-aa8a-f88c4d712158" /><br>leap.tardate.com</td>
  </tr>
</table>

## How does it work?

The primary creates a changing magnetic field that couples energy into the secondary. Driving the secondary near its resonant frequency lets its voltage build up.

- **Conventional SSTC and Slayer Exciter** → the driver or feedback sets the switching frequency near the secondary resonance. The primary usually has no separately tuned LC tank.
- **SGTC and DRSSTC** → the primary winding and its tank capacitor also resonate. The two resonant circuits are coupled. [Dual-resonant design overview](https://www.idc-online.com/technical_references/pdfs/electronic_engineering/Dual_Resonant_Solid_State_Tesla_Coil_1.pdf)
- **Top load** → adds capacitance, shifts the secondary’s resonant frequency and changes where discharges start.
- **Coupling** → depends on how the coils are positioned. Moving them changes how strongly the primary drives the secondary.

### Slayer Exciter

A Slayer Exciter switches DC through the primary with one transistor. Feedback keeps it oscillating near the secondary’s resonant frequency.

**Simplest circuit out there:** <br>
<img width="524" height="279" alt="c1GkH" src="https://github.com/user-attachments/assets/4f15524a-fed5-430d-8a73-72b8f6a8b076" /> <br>
**Secondary turns:** 300-350 turns ( most articles/videos suggest 275 ) <br>
**Secondary wire** 30 AWG (0.255 mm) to 32 AWG (0.202 mm), bare conductor diameter. [AWG size chart](https://support.bradyid.com/articles/en_US/Knowledge/AWG-American-Wire-Gauge-Sizes-and-Diameters) <br>
**Secondary diameter:** most use 2cm diameter ( 1.5 - 2.5cm is good ) <br>
Secondary length will be around 7cm <br>

**Primary turns:** try with 3, 4 and 5 ( 3 should work good) <br>
**Primary wire** 22 AWG (0.644 mm) <br>
**Primary placement** Around the lower part of the secondary, with some space between them. The height affects coupling. <br>

**Resistor** 22 kΩ is a starting point. Lower resistance can give a stronger field and a hotter transistor. Higher resistance can give a weaker field. <br>

**Transistor** <br>
PN2222 / KN2222 are starting points. Check the exact part’s pinout and ratings. The headline current rating varies across parts in the 2222 family and needs operating margin. [Example 2222-family datasheet](https://www.onsemi.com/download/data-sheet/pdf/p2n2222a-d.pdf) <br>
BD139 / TIP31C are other parts to try. Check the pinout before swapping. <br>
I’d skip BC547 / BC548 for this build. A 2N3904 can also heat up quickly. <br>

**Better results with this circuit:** <br>
<img width="620" height="420" alt="bMg92" src="https://github.com/user-attachments/assets/f99f46a5-d429-4723-916e-b9b2d3734df6" /> <br>
**Secondary turns** 200–500 turns. I made one with 250 turns on a 3 cm diameter former using 0.25 mm wire. <br>
**Secondary wire** Up to about 0.5 mm (24 AWG is 0.511 mm). Thinner wire fits more turns but has more resistance per metre. <br>
**Secondary diameter:** 3cm ±0.5cm <br>
The wound length depends on turn count, wire diameter and spacing. <br>

**Primary turns:** try with 1 first <br>
**Primary wire** About 1.3–2 mm (16 AWG is 1.29 mm and 12 AWG is 2.05 mm). <br>
**Primary placement:** Leave 5mm - 10mm air gap <br>
**Primary height** Keep it around the lower part of the secondary. <br>

**Fixed resistor** 47 or 50 Ω is a common starting value. 5 W and 10 W are example ratings. Check actual dissipation with margin. A small resistor here can start smoking. Keep the power resistor fixed. The separate adjustment pot is the one you turn. <br>

**Filter capacitor** 1–4.7 µF. 4.7 µF has always worked well for me! Use a suitably rated film or ceramic part here. <br>

**Transistor + heatsink** <br>
IRF540 is my pick for this circuit. IRF640 or IRF740 are alternatives, but the pot setting for startup can change. I’d skip the IRFZ44N here. Switching spikes can kill a part even when the supply voltage looks low.

**Before you power on the circuit**  
Start with an isolated, current-limited 12 V DC supply. Double-check the supply wiring first. I shorted the output of a monitor adapter and the monitor wouldn’t turn on afterward.

Watch the MOSFET’s gate-to-source voltage and heating separately. The gate rating applies to the voltage between gate and source, including spikes. A heatsink deals with temperature. Adding a second MOSFET in parallel to this simple layout can leave one part doing most of the switching.

### Driverless SSTC

**⚠️ This circuit is connected directly to the mains. There is NO isolation from the wall outlet.** Even points marked as circuit ground can be live relative to earth. This section is a design overview. Mains builds and measurements require qualified review and appropriate equipment.

<img width="1024" height="602" alt="sstc" src="https://github.com/user-attachments/assets/6e0628b2-fc77-451d-95c5-cb1200d915b3" />

The rectified mains supplies the power stage, the MOSFET switches the primary, and feedback from the secondary keeps the circuit oscillating. [Original circuit write-up](https://www.instructables.com/Simplest-POWERFUL-Solid-State-Tesla-Coil-SSTC/)

**Why the switch matters**  
An IGBT is a poor drop-in swap for the MOSFET in this circuit. Its turn-off current tail can increase switching losses and heating at these frequencies. An IGBT can make sense in a DRSSTC designed around one.

**What can go wrong**  
Melted wiring, an overheated rectifier, a failed clamp diode or cracked capacitors are all reasons to stop. A blown fuse is a fault symptom. Work out what failed before any further use.

### Class-E SSTC

**Look at the drain voltage when the MOSFET turns on.** While the MOSFET is off, the drain voltage rises into a hump and comes back down. Ideally it reaches almost **0 V with a flat slope** just as the MOSFET turns on. If voltage is still across it, the MOSFET discharges the remaining capacitance through its own channel. Do that every cycle and it heats up fast. Low primary current alone doesn’t tell you if you got this right.

**What the parts do**

- **Feed inductor (RF choke)** → feeds DC to the drain and limits how much RF current flows back into the supply.
- **Capacitor across drain and source** → shapes the drain voltage while the MOSFET is off. The MOSFET already has output capacitance (`Coss`), so swapping the MOSFET can change the waveform even if you leave the external cap alone.
- **Series inductor and capacitor** → set the impedance the MOSFET sees at the switching frequency. That affects whether the drain voltage comes back down in time. In some Class-E SSTCs, the coil resonator itself supplies the resonant behavior. [Richie Burnett’s HF-SSTC](https://www.richieburnett.co.uk/hfsstc.html)
- **`R` in the textbook schematic** → represents the load. The resistor in series with the **gate** controls switching speed and helps damp gate ringing. [TI gate-resistor guide](https://www.ti.com/lit/ab/slla385a/slla385a.pdf)

**Schematic and waveforms**  
Start with [Fig. 3 in Nathan and Alan Sokal’s Class-E paper](https://web.eecs.utk.edu/~dbouldin/protected/sokal-jun75.pdf#page=5). It uses a bipolar transistor, but you can still see the feed inductor, shunt cap, series network and load. In [Fig. 4](https://web.eecs.utk.edu/~dbouldin/protected/sokal-jun75.pdf#page=6), compare **(e) clean turn-on** with **(b) turn-on with voltage still across the switch**. The bottom trace in each pair is the switch voltage.

**What changes on a Tesla coil?** Once a streamer forms, the load changes. A circuit can switch cleanly before breakout and lose that clean turn-on afterward. That’s why it helps to look at the gate and drain traces together. Compare where the drain voltage is at turn-on before and after the load changes. [Burnett’s notes on load matching](https://www.richieburnett.co.uk/hfsstc.html#:~:text=It%20is%20worth%20bearing%20in%20mind)

### Cool stuff: <br>
VERY nice SSTC design -> https://www.youtube.com/watch?v=4ZO1F67GnUg <br>
The gold standart -> https://www.tesla.nu/programs/javatc/javatc.html <br>
Flat pancake calculator -> https://coil32.net/online-calculators/flat-spiral-pancake-tesla-coil.html <br>

Less cool but still cool: <br>
Other calculators and circuits here -> https://classictesla.com/home/resources/ <br>
formulas -> https://teslaresearch.jimdofree.com/tesla-coils/formulas-for-tesla-coils/ <br>
Clasic SGTC -> https://deepfriedneon.com/tesla_guide.html <br>

# Still working on this! More circuits are comming soon!

### More bench references

- [Measuring secondary resonance · Eastern Voltage Research](https://www.easternvoltageresearch.com/tesla-coil-workshop/measuring-the-resonant-frequency-of-your-secondary-coil/) — A scope and signal-generator example that shows what the top load does to the resonant frequency.
- [DIY Tesla Coil Tuner · Terry Fritz](https://hotstreamer.deanostoybox.com/TeslaCoils/Misc/TCT/TCT.htm) — A simple 555-based alternative if you don’t have a function generator.
- [Oscilloscope Probe Primer · Tektronix](https://www.tek.com/en/documents/whitepaper/abcs-probes-primer) — See how the probe’s ground lead can add ringing that looks like it came from the circuit.
- [MOSFET and IGBT Gate Drivers · Texas Instruments](https://www.ti.com/lit/ml/slua618a/slua618a.pdf) — Go here for gate charge, the Miller plateau, and how high-side and transformer-isolated drivers work.
- [942C Polypropylene Pulse Capacitor Datasheet · Cornell Dubilier](https://www.tme.eu/Document/8b6cc38c7f56cf82de22b663199af0f0/942C.pdf) — A real datasheet to practice reading pulse ratings. Compare `dV/dt`, RMS current, and voltage derating.
