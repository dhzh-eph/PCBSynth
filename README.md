# TITLE

Buck Converter source --> https://www.youtube.com/watch?v=AmfLhT5SntE&t=153s </br>
https://www.youtube.com/watch?v=vQtKPedhi84 <-- this video explains it EXTREMELY well </br>

## Buck Converter Purpose

The general purpose of a Buck Converter is to take a higher DC voltage and convert it to a lower DC voltage. Generally this is so that certain PCBs or embedded devices can be powered without destroying or overloading internal function. 

An example would be taking 120 V AC from a wall outlet, converting that from AC to DC through a full bridge rectifier with smoothing capacitors, and overloading that directly into say an ESP32, which would most certainly cause the device to burn (considerations on peak voltage = RMS voltage * sqrt(2), RMS measures AC). 

If it's to be done safely, using a transformer (which isolates and steps down AC) or wall adapter first to isolate AC, a full bridge rectifier to convert and then smooth with capacitors, and then a buck converter is used to bring the lower DC voltage to around 3.3V, and feedback resistors for sensing output voltage, then the ESP32 can function without burning (this is a simplified explanation, there are always many other components used along with buck converters like resistors and voltage dividers). 

Instead of designing a transformer, it is easier to buy a wall adapter. So for a general 120 V AC, can use a 24 V DC wall adapter to allow step down to 15V.

## Pros and Cons of Buck Converter

The benefit of buck converter over other step down voltage systems like voltage dividers is it is much more stable, does not waste power through heat, relatively easy to set specific voltage requirements with certain parameters, and it decreases voltage while it increases current. However, a voltage divider steps down voltage by dissipating extra voltage through heat, which may wear down components over a long period of time and wastes extra power. For our case, can go with common voltage outputs, 3.3V, 5V, 9V, 12V, 15V. 

Lastly, we may also want to use a MOSFET or schottkey diode of sorts, to prevent reverse polarity. Using a PMOS since its generally better for higher potential sitting at its source. Gate can be grounded for lower voltage, since to turn on PMOS requires Vsg >= Vth and that PMOS turns ON for 0, OFF for 1. NMOS is less ideal, because the gate would require a separate voltage source that is higher so that Vgs >= Vth. We also need to consider whether we want the PMOS in SATURATION or TRIODE.

So if the PMOS is in SAT, this would mean that there is a relatively larger voltage drop across the drain and source. Since we want drain and source to be more or less equal to 24V, we will select TRIODE, as the drain and source difference can be less.

As such, setting a PMOS would look something like this.

https://www.youtube.com/watch?v=IrB-FPcv1Dc <-- power protection, discussion of how to select PMOS models, clamping with ZENER diode
<img width="1622" height="1074" alt="image" src="https://github.com/user-attachments/assets/362057b1-e331-488e-a52e-45888c81c1ec" /> reference from video </br>

https://www.youtube.com/watch?v=YYz2ghwiFYI <-- altium reverse polarity

https://github.com/hulryung/kicad-lcsc-manager <-- used for plugin for LCSC to import specific symbols into KICAD

https://www.alldatasheet.com/datasheet-pdf/view/1529246/TECHPUBLIC/TP6841S6.html <-- general basic schematic
<img width="2348" height="708" alt="image" src="https://github.com/user-attachments/assets/23fa5f46-c653-4327-a330-2061181939d5" /> example schematics </br>

<img width="548" height="496" alt="image" src="https://github.com/user-attachments/assets/ea9619ec-233e-4611-bb9e-dec289b22ec6" />

## Design calculations and Parts Research

Using the given equations from the designers, parameters can be evaluated to allow for 15V output. Using Vout = 15V, VIN = 24V, fOSC = 800k, deltaL = 0.3 * 0.7A (choosing 0.7A to prevent hardlining on limit of 0.8A).
Using the equations gives R1/R2 = 17.75, chose to have 178k and 10k, and L > 33.5 uH so chose 47 uH. The rest of the values are kept the same as they do not need to be changed for altering Vout.
<img width="1000" height="830" alt="image" src="https://github.com/user-attachments/assets/482347c3-437d-45b4-9714-15a9e72123d5" />
<img width="828" height="310" alt="image" src="https://github.com/user-attachments/assets/f543cbfa-8fd4-4423-88ec-b62f9bc728c7" />

Since it's 24V DC from the wall adapter, can use a 40V P-channel MOSFET. Looking at datasheet for Si4447ADY (SO-8), VthMax = 2.5V, VgsMax = 20V, and VdsMax = 40V. Using a common 12V zener diode (BZX84C12LT1G) can drop gate potential down to within VgsMax. Resistor of 100k ohms can be used as a general standard.
https://www.vishay.com/docs/67189/si4447ad.pdf <-- datasheet for Si4447ADY
https://www.alldatasheet.com/datasheet-pdf/view/1444741/ONSEMI/BZX84C12LT1G.html <-- 12V zener diode (BZX84C12LT1G)

First, will test general DC sweep (24V to -24V) for polarity protection using LTspice. Importing approximate models and testing with a test load gives this result.
<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/6416dd66-8ade-469f-a2a3-651bc2aeee68" />
 </br>

It can be seen that it is in triode, as it sweeps down linearly. (Close inspection with a cursor shows it's linear ALMOST 1:1). The gate to source below also shows expected results, that gate is around 12V, and decreases down to slightly above zero. When the input is fed reverse polarity, gate is also shown to receive barely any input.

<img width="2880" height="782" alt="image" src="https://github.com/user-attachments/assets/59bdf376-064a-47f4-8353-0dfa308679b2" /> </br>
As for the negative range (0V to -24V), it can be seen that the MOSFET quickly clamps down when reverse polarity occurs (lowest of -160uV), allowing for the load to remain mostly protected.

<img width="2878" height="716" alt="image" src="https://github.com/user-attachments/assets/cc0a1fe4-396f-497c-ab51-39c8e2d69b09" /> </br>

#### sources used
https://www.youtube.com/watch?v=d8ug0NbaIds <-- amplifier types

https://www.youtube.com/watch?v=GypQx7ZjBp4 <-- audio jack clarification

https://www.youtube.com/watch?v=RMPezTH0cck <-- audio amplifier design

https://www.youtube.com/watch?v=a1me-uY2OVg <-- pcb design for audio
https://www.youtube.com/watch?v=Ckucr5ttSFg <-- dj mix
https://www.mouser.com/pdfDocs/understanding-audio-jack-switches-and-schematics_mouser.pdf <-- info on jack config <br/>


https://www.youtube.com/watch?v=QBatvo8bCa4&list=PLHeL0JWdJLvTuGCyC3qvx0RM39YvopVQN&index=1&t=955s <-- audio jacks <br/>

Distortion can occur if not using +VCC and -VCC since it would be limited to just +VCC and 0V (ground). In cases where one chooses to use two batteries for the +VCC and -VCC, one would require two batteries being used and with their pins wired to ground. 

However, we will need a coupling capacitor after because the reference level of 0V between +VCC and -VCC is not necessarily 0V potential (primarily in cases where +VCC and -VCC are different values). This is also because it can block DC (prevents offset voltage), allows for headroom, while allowing AC and will hence protect the audio equipment.

oscillator source --> op-amp buffer --> RC filter (highpass) --> voltage divider --> output jack
