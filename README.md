# Profiling Float Project // By Ryan Yeung
An ESP32-based automated profiling float system for water measurements using MS5837 pressure/temperature sensor.


## Building the profiling float

We built this float to move through the water column and record pressure and temperature along the way. The MS5837 takes the readings, and an ESP32 runs the motor sequence and serves a local web interface for setup and testing. The electronics sit inside a waterproof housing.

### 1. Get the sensors and motion working

We started with a stepper-driven version. The ESP32 read the pressure sensor over I²C and used two limit switches to stop travel at the ends of the mechanism. The stepper firmware below describes a cycle that descends, pauses for measurements, and then ascends. Bringing up the pressure sensor and switches individually made it easier to tell a wiring problem from a motor-control problem.

### 2. Put the wiring on a PCB

The first PCB held the ESP32, an A4988 stepper driver, and connectors for the pressure sensor, motor and limit switches. It also gave us a reference for component placement and connector access when we drew the next board.

![Earlier PCB layout showing the ESP32 on the left, the A4988 and motor connector on the right, and the sensor and switch headers along the top](docs/images/stepper-pcb-layout.png)

*Earlier stepper PCB. The firmware instructions below cover this version.*

### 3. Redraw the board for the DC motor

For Rev N, we switched to a reversible DC motor and a TB6612FNG driver. The two-layer carrier is about 100 × 80 mm, with four M3 mounting holes and sockets for the 30-pin ESP32 development board. The top-plate rotary switch interrupts battery positive before it reaches the driver’s motor supply and the Mini560 buck converter. The buck supplies 3.3 V to the ESP32, sensors and driver logic. Separate XT30 connectors serve the battery, switch and motor. The switch connector uses both contacts for the positive-side loop, so we label the three plugs by function.

We kept the MS5837, added an MPU6050 IMU to the same GPIO21/GPIO22 I²C bus, and added a two-pin input for a photoresistor. The DC driver uses PWM on GPIO27, direction inputs on GPIO26 and GPIO25, and standby on GPIO32. The LDR uses GPIO34 through a voltage divider.

![Rev N assembly drawing showing the modules, connectors, resistors and capacitors](docs/images/rev-n-assembly.png)

### 4. Check the board against the physical modules

Comparing the module photos with the PCB top view caught an MPU6050 header reversal. We moved the square VCC pad to the top and INT to the bottom so the module can sit component-side up with its body extending to the right. The TB6612FNG and Mini560 each seat 180° from the orientation in their reference photos. We checked the order of AIN1 and AIN2 at the driver header and verified that the 12 V input and 3.3 V output land at the correct ends of the Mini560.

We also separated the motor supply and 3.3 V rails, verified the shared ground through the copper pours, and rechecked the small sensor pad clearances and mounting holes. The two plots below use the same viewing orientation.

| Top copper | Bottom copper, viewed from the top |
| --- | --- |
| ![Rev N top copper, footprint outlines and board edge](docs/images/rev-n-top-copper.png) | ![Rev N bottom copper, footprint outlines and board edge, viewed from the top](docs/images/rev-n-bottom-copper.png) |

### 5. Verify before assembling

The Rev N KiCad check reported zero design rule violations and zero unconnected pads. A separate check of the manufacturing Gerbers found all 14 nets continuous and all 23 unused pads isolated. Those checks cover the design files. Native EasyEDA DRC, physical fit and operation under motor load still need confirmation.

For the first build, verify the header spacing and MS5837 cable pin order against the actual parts. Bring up the Mini560 by itself and measure its 3.3 V output before plugging in the ESP32 and sensors. Then test the motor with the actual battery, external fuse and switch while checking for supply dips or ESP32 resets. The carrier has footprints for four supply capacitors so they can be fitted during bring-up.

## Original stepper version and firmware notes

The setup, wiring and operating instructions below describe the stepper-driven version. [ESP32.ino](ESP32.ino) still sends step and direction signals. Rev N needs firmware that drives the TB6612FNG and handles the revised hardware.

# Step By Step
1. Download the ESP32.ino
2. Use the arduino IDE, download the ESP board library
<img width="196" height="25" alt="image" src="https://github.com/user-attachments/assets/461de9f4-e31e-4bcb-94f3-0e19d5db4e64" />

3. Change to QIQ
<img width="580" height="53" alt="image (1)" src="https://github.com/user-attachments/assets/8703dccc-c23d-4ab1-8618-4a01f6d4fe4a" />

4. Upload speed can be adjusted faster
<img width="603" height="100" alt="image (2)" src="https://github.com/user-attachments/assets/938a8ade-f2ee-4045-8e7a-6422df6e0f56" />

Remark: 
- You can flash the code onto the ESP32 through wifi (connect to the SSCFloat Wifi) so no need to disassemble the float each time you guys want to change the code, however make sure OTA is at the end of the code
- CHANGE THE NAME OF THE WIFI - if you are running two different ESP32s - or else the WIFI SSID would clash and break

# Commmon Errors
- Pressure sensor is 3v not 5v so if data that comes out is weird then check power source
- Float wifi and web server will **NOT** turn on if **NO** pressure sensor is detected
- If the stepper motor does not stop when it reaches the top / bottom -> Button connection may have been inverted

## Hardware Requirements

- ESP32 Development Board
- MS5837 Pressure/Temperature Sensor
- Stepper Motor
- 2x Limit Switches
- Power Supply
- Waterproof Housing

## Pin Connections

### Sensor Connections
- MS5837 SDA → GPIO21 (D21) [WHITE cable]
- MS5837 SCL → GPIO22 (D22) [GREEN cable]

### Stepper Motor
- Direction Pin → GPIO5 (D5) (BLUE)
- Step Pin → GPIO4 (D4) (GREEN)

### Buttons/Switches
- Bottom Limit Switch → GPIO13 (D13) (Button TOP)
- Top Limit Switch → GPIO14 (D14) (Button Bottom)


## WiFi Setup

The device creates an Access Point with:
- SSID: SSCFloat
- Password: DT1234dt
- IP Address: 192.168.4.1

## Web Interface

- `/data` - View pressure and temperature readings
- `/control` - Control stepper motor sequence

## Operation

1. The float performs continuous pressure/temperature measurements
2. Motor sequence can be triggered via web interface
3. Sequence includes:
   - Descent until bottom limit switch
   - Wait for float detection via ultrasonic sensor
   - 45-second measurement pause
   - Ascent until top limit switch

## Development

Built using Arduino IDE or PlatformIO. Required libraries:
- MS5837
- WiFi
- WebServer
- Wire
- ArduinoOTA
- Update

## OTA Updates

Supports both ArduinoOTA and web-based OTA updates for easy firmware deployment.
Can use WIFI to flash onto the ESP32 through connecting to it's WIFI
