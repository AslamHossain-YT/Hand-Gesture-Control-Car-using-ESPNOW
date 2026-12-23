# How the code works

Two ESP32 boards talk to each other wirelessly over **ESP-NOW** (a fast, low-latency, WiFi-router-free protocol): one is worn as a "glove"/controller with an MPU6050 motion sensor and sends tilt data; the other sits on the car and drives the motors accordingly.

## `Find_MAC_Address.ino`
A tiny helper sketch — prints the ESP32's own WiFi MAC address every 2 seconds. Run this on the **receiver** (car) board first; you need its MAC address to hard-code into the transmitter.

## `motor_direction_test.ino`
Runs both motors forward at a fixed test speed on boot, to confirm the L298 motor driver wiring before anything else.

## `Transmitter_Code.ino` (the glove/hand unit)
1. Reads an **MPU6050** accelerometer over I2C (`Wire.begin(21, 22)`).
2. Converts raw acceleration (`ax, ay, az`) into **tilt angles** using `atan2()` — `angleX` (left/right tilt) from Y/Z acceleration, `angleY` (forward/back tilt) from X/Z acceleration — then clamps each to ±45°.
3. Maps each angle to a joystick-like range of -1000..1000, with a dead zone (anything under 200 is snapped to 0) so small hand tremor doesn't jitter the car.
4. Sends that `{x, y}` struct over **ESP-NOW** to the receiver's hard-coded MAC address (`esp_now_send`), about 20 times a second (50ms delay). The `onSent()` callback just logs whether each send succeeded.

**ESP-NOW setup notes in this code**: it forces WiFi channel 1 on both ends (`esp_wifi_set_channel(1, ...)`) — ESP-NOW peers must be on the same WiFi channel to talk to each other, so if your receiver is on a different channel (e.g. because it also joins a WiFi network elsewhere) you'd need to match it here.

## `Receiver_Code.ino` (the car)
1. Registers an ESP-NOW receive callback (`onReceive`) that fires whenever a packet arrives from the transmitter; it unpacks the `{x, y}` struct and calls `driveMotors()`.
2. `driveMotors()` applies its own dead zone, then does a classic **tank-style mix**: `motorA = y + x`, `motorB = y - x` (forward/back tilt drives both motors together, left/right tilt speeds up one side and slows the other), scaled from the -1000..1000 range down to -255..255 PWM.
3. `setMotor()` sets a motor's direction pins based on the sign of the speed and writes the magnitude as PWM.
4. **Fail-safe**: `lastReceiveTime` is updated on every packet; if more than 500ms passes with no new packet (glove out of range, turned off, etc.), `loop()` calls `stopMotors()` — so the car won't run away if it loses the connection.

## Setting it up
1. Flash `Find_MAC_Address.ino` to the car's ESP32, note the MAC address it prints.
2. Put that MAC address into `receiverAddress[]` in `Transmitter_Code.ino`.
3. Flash `Receiver_Code.ino` to the car, `Transmitter_Code.ino` to the glove unit (with the MPU6050 wired to SDA=21/SCL=22).
4. Check motor wiring first with `motor_direction_test.ino`.

Needs the `MPU6050` library (electroniccats or i2cdevlib) installed in the Arduino IDE. See `Transmitter-Circuit.jpg` and `Receiver Circuit.jpg` for wiring.
