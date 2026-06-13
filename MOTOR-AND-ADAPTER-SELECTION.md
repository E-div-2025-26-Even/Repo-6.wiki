<h2>7.1 MOTOR SIZING CALCULATIONS</h2>

<h3>Cradle Rocking Motor Calculations</h3>

<p><b>Assumptions:</b></p>

<ul>
<li>Weight of acrylic cradle structure = 0.25 kg</li>
<li>Weight of base platform = 0.35 kg</li>
<li>Weight of motor linkage and rods = 0.15 kg</li>
<li>Weight of electronics (ESP32, L298N, DHT11, INMP441, wiring) = 0.10 kg</li>
</ul>

<p>
Total Mass = 0.25 + 0.35 + 0.15 + 0.10
<br>
Total Mass = 0.85 kg
</p>

<p>
Force (F) = Mass × Gravity
<br>
F = 0.85 × 9.81
<br>
F = 8.34 N
</p>

<p>
Assumed Crank Radius (r) = 0.04 m
</p>

<p>
Torque Required (T) = F × r
<br>
T = 8.34 × 0.04
<br>
T = 0.334 N·m
</p>

<p>
Considering Factor of Safety (FOS) = 1.5
<br>
Design Torque = 0.334 × 1.5
<br>
Design Torque = 0.50 N·m
</p>

<p>
<b>Therefore:</b> A 12V DC Geared Motor capable of producing torque greater than
0.5 N·m is selected for smooth cradle rocking motion.
</p>

<hr>

<h2>7.2 ADAPTER CALCULATIONS</h2>

<h3>Adapter Selection</h3>

<p>
ESP32 Current Consumption = 250 mA
<br>
INMP441 Microphone Current Consumption = 1 mA
<br>
DHT11 Sensor Current Consumption = 3 mA
<br>
L298N Driver Current Consumption = 100 mA
<br>
12V DC Geared Motor Current Consumption = 800 mA
</p>

<p>
Total Current Requirement
<br>
I = 250 + 1 + 3 + 100 + 800
<br>
I = 1154 mA
<br>
I = 1.154 A
</p>

<p>
Including safety margin:
<br>
Required Current ≈ 1.5 A
</p>

<p>
<b>Therefore:</b> A 12V, 2A DC Adapter is selected to provide sufficient power for
the ESP32, sensors, motor driver, and DC geared motor.
</p>