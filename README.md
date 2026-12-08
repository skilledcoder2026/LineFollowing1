# Line Following Robot

A two-wheel robot that follows a black line on the floor by itself. An Arduino Nano reads 5 infrared sensors under the front of the robot. Depending on which sensors see the line, it speeds up one wheel and slows the other through a TB6612FNG motor driver, so the robot steers back onto the track.

## Why I made this
I picked a line follower because it needs all three parts of a robot at once: a body, wiring and code. I had only used them separately before. I wanted to design the chassis myself in Fusion 360 so every motor, board and battery has a place that I planned from datasheets and product pages , instead of using a ready-made kit.

## Status
CAD, circuit plan and code are done. The robot is not built yet and the code has not run on real hardware, so every number in the code is a starting guess. I will update this section after the first test.

## How to use it
1. Print `CAD/chassis.stl` (PLA, 0.2 mm layers, no supports needed for the plate).
2. Build and wire it using the assembly guide and pin map below.
3. Open `CODE/line_follower.ino` in the Arduino IDE, pick Board: Arduino Nano and the right port, and upload.
4. Tape a black line (electrical tape) on a white surface, put the robot on it with the sensors over the line, and switch it on.
5. If it wobbles or leaves the line, follow the Calibration section.

## Built with
- Arduino Nano (CH340 clone)
- 5-channel TCRT5000 IR sensor array
- TB6612FNG motor driver module
- 2 TT gear motors with 65 mm wheels
- 2 x 18650 cells and an MP1584 buck converter for 5V
- Fusion 360 for the chassis, Arduino IDE for the code

## Bill of materials
Full list with prices, links and the total cost is in [`BOM.csv`](BOM.csv).

## Circuit diagram
<img width="729" height="455" alt="circuit_diagram" src="https://github.com/user-attachments/assets/0346d820-ff8f-4404-a4d7-b3289c33479e" />

The tool I drew this in only offered 1 uF capacitors, so both big capacitors show as 1 uF. The real build uses 470 uF at the motor supply (driver VM) and 100 uF on the 5V line.

## Pin map
Board: Arduino Nano.

| Arduino pin | Connects to | Purpose |
|---|---|---|
| A0 to A4 | Sensor outputs 1 to 5 (A0 is the far left) | Read the line |
| D5 | Driver PWMA | Left motor speed |
| D7 | Driver AIN1 | Left motor direction |
| D8 | Driver AIN2 | Left motor direction |
| D6 | Driver PWMB | Right motor speed |
| D9 | Driver BIN1 | Right motor direction |
| D10 | Driver BIN2 | Right motor direction |
| D4 | Driver STBY | Turns the driver on |
| 5V | Driver VCC, sensor 5V | Logic power |
| GND | All grounds | Common ground |

### Power and load connections

| From | To |
|---|---|
| Cell 1 negative | Cell 2 positive (series junction) |
| Pack positive | Power switch |
| Power switch | Driver VM and buck converter input |
| Pack negative | Common GND |
| Buck converter output (5V) | Arduino 5V, driver VCC, sensor 5V |
| Driver AO1 and AO2 | Left motor |
| Driver BO1 and BO2 | Right motor |
| 470 uF capacitor | Across driver VM and GND |
| 100 uF and 0.1 uF capacitors | Across the 5V line and GND |
| 0.1 uF capacitor | Across each motor's terminals |

### Before wiring
- Set the buck converter to 5.0V with a multimeter before the Arduino or the sensors touch it.
- With the switch off, the buck input and the driver VM should read 0V.
- Do not plug USB into the Nano while the buck converter is also feeding its 5V pin.

## CAD
Files are in the `CAD/` folder:

| File | What it is |
|---|---|
| `chassis_v1.f3d` | Fusion 360 source with the parameters table |
| `chassis.step` | Printable chassis only |
| `chassis_assembly.step` | Chassis plus dummy boxes for the electronics, motors, wheels and battery |
| `chassis.stl` | Mesh for the slicer |

How the chassis was made:
1. A dummy box for each part, driven by a parameters table , sized from datasheets and product pages.
2. Base plate and motor rails.
3. Sensor shelf, caster holes, pockets for the Nano and driver, battery strap slots.
4. Wheels and sensor bar added, interference check shows no overlaps.

<img width="650" height="400" alt="Screenshot 2026-11-09 at 3 22 18 PM" src="https://github.com/user-attachments/assets/ca16a32d-f2d2-44be-b5b8-f57f666948a5" />

<img width="650" height="400" alt="Screenshot 2026-11-09 at 3 23 04 PM" src="https://github.com/user-attachments/assets/82b3c079-711e-41cf-8720-c32c165198f1" />


<img width="650" height="400" alt="Screenshot 2026-11-09 at 3 25 26 PM" src="https://github.com/user-attachments/assets/534cea31-0a5f-486c-8649-162f60cb1ebe" />


<img width="650" height="400" alt="Screenshot 2026-11-09 at 3 25 55 PM" src="https://github.com/user-attachments/assets/4c664efe-1f33-4ec2-8af6-f183e07e4383" />

<img width="1512" height="921" alt="Screenshot 2026-11-15 at 6 31 28 PM" src="https://github.com/user-attachments/assets/e7759682-b94a-4327-aeeb-04bda3552ccf" />

### What is mine and what is from GrabCAD

Designed by me: the base plate, motor rails, pockets, battery strap slots, sensor shelf and sensor bar.
From GrabCAD: MOTORS , TIRES , Battery Holder

### How parts are attached
- Motors: held to the rails with cable ties through the rail slots.
- Caster: 2 x M3 x 10 screws and nuts.
- Sensor bar: 2 x M3 x 16 screws with nylon standoffs under the front shelf.
- Nano, driver and battery holder: sit in pockets, battery holder strapped down with cable ties.

## Assembly guide
This is the order I plan to build it in. I haven't done it yet, so it may change.

1. Measure every part with calipers and compare the numbers with the parameters in the Fusion file(estimate depending on the sizes of part ).
2. Print the chassis and check that the motors fit between the rails.
3. Solder wires to the motors and put a 0.1 uF capacitor across each one.
4. Fit the motors, the wheels and the caster.
5. Wire the battery holder, the switch and the buck converter only. Set the output to 5.0V, then switch off.
6. Mount the Nano, the driver and the battery holder in their pockets and strap the battery down.
7. Wire the rest using the pin map. Keep the motor wires away from the sensor wires.
8. Hang the sensor bar under the front shelf on standoffs, about 3 to 4 mm above the floor.
9. Test with the wheels lifted off the ground. Both wheels should turn forward. If one turns backward, swap that motor's two wires.
10. Test on a track of black tape on white paper, with wide gentle curves first.

## Calibration
- Set PRINT_MODE to true, upload, and open the Serial Monitor at 9600 baud. Read the numbers with the sensors over tape and then over paper to find the threshold.
- Set BLACK_IS_HIGH to match whether the line reads high or low.
- If the robot steers away from the line, reverse the WEIGHTS order or flip the sign of the correction.
- Start with Kd at 0, raise Kp until it follows a straight line, then raise Kd until the wobble goes away.
- If it flies off sharp turns, lower BASE_SPEED.

## Things that might go wrong
I haven't built it yet, so these are things I expect, not things I have seen.
- The motors don't move. The STBY pin must be HIGH, and the driver needs power on both VM and VCC.
- The Arduino resets when the motors start. A bigger capacitor on the motor supply is the likely fix.
- The motors get too much voltage. The battery gives about 7.4 to 8.4V and many TT motors are rated lower, so the code caps the speed at 180 out of 255.
- The robot loses the line on a tight curve. Lower the speed or move the sensors further ahead of the wheels.
- The Nano doesn't show up on the computer. The CH340 chip may need a driver.

## Safety
Use protected 18650 cells and charge them outside the robot. Take them out if it will sit unused for a long time. Ask an adult to help with soldering and charging.
