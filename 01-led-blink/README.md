# 01 – LED Blink

Blinks an LED on and off every second using an Arduino Uno.

**Simulate it:** [Open in Tinkercad](https://www.tinkercad.com/things/lIVMMrsMnna-led-blink/editel?returnTo=%2Fdashboard%2Fdesigns%2Fall)

![Circuit](circuit.png)

## Components
- Arduino Uno R3
- Red LED
- 220 Ω resistor
- Breadboard + jumper wires

## How it works
- Digital pin 3 → 220 Ω resistor → LED anode (+) → LED cathode (−) → GND
- The resistor limits current so the LED and the pin aren't damaged
- The code sets the pin HIGH (LED on) for 0.5 s, then LOW (LED off) for 0.5 s, in a loop

## What I learned
- How a breadboard's columns are internally connected
- LED polarity: the anode must face the higher voltage, or it won't light
- `pinMode`, `digitalWrite` and `delay` in Arduino
