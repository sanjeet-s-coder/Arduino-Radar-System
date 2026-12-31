# Arduino Radar

A small radar-style scanner. A servo sweeps an ultrasonic sensor back and forth while a color screen draws the sweep, the angle and the distance to whatever is in front of it.

I built it for my high school Digital Electronics class and designed a 3D-printed enclosure for it in Autodesk Inventor.

## How it works

1. The servo turns the sensor one step at a time.
2. At each step the HC-SR04 sends a 10 µs trigger pulse. The echo time gives the distance: `distance = time × 0.034 / 2`, in centimeters.
3. The screen draws a green sweep line with a fading trail, and a red line when something is close.

## Wiring

| Part | Arduino pin |
|---|---|
| HC-SR04 trigger | 6 |
| HC-SR04 echo | 5 |
| Servo signal | 3 |
| ST7735 display CD (data/command) | 9 |
| ST7735 display CS | 10 |
| ST7735 display reset | 8 |
| ST7735 display clock and data | Hardware SPI pins (13 and 11 on an Uno or Nano) |

## Run

1. Install the **Ucglib** library from the Arduino Library Manager. Servo and SPI usually come with the Arduino IDE.
2. Open `Arduino-Radar-System.ino`, choose your board and upload.
3. Open the Serial Monitor at 9600 baud to see raw distances.

## What I learned

The display wouldn't work at first because my library didn't match the screen's driver chip. Switching libraries fixed it.

## Limits

- The close-object threshold is 30 cm in one sweep direction and 10 cm in the other.
- The program waits for each echo, so the sweep slows down when nothing is in range.
