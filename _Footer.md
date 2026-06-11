<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Motor and Adaptor Calculations</title>
    <style>
        body{
            font-family: Arial, sans-serif;
            margin:40px;
            line-height:1.6;
            background:#f4f4f4;
        }
        .container{
            background:white;
            padding:25px;
            border-radius:10px;
            box-shadow:0 0 10px rgba(0,0,0,0.1);
        }
        h1,h2{
            color:#003366;
        }
        table{
            width:100%;
            border-collapse:collapse;
            margin:15px 0;
        }
        table, th, td{
            border:1px solid black;
        }
        th, td{
            padding:10px;
            text-align:center;
        }
        .formula{
            background:#eef;
            padding:10px;
            border-radius:5px;
        }
    </style>
</head>
<body>

<div class="container">

<h1>Motor and Adaptor Calculations</h1>

<h2>1. Motor Selected</h2>

<p><strong>Motor Type:</strong> Servo Motor</p>
<p><strong>Controller:</strong> ESP32</p>
<p><strong>Control Pin:</strong> GPIO 26</p>

<h3>Reasons for Selection</h3>
<ul>
    <li>Precise angular position control.</li>
    <li>Easy interfacing with ESP32 using PWM.</li>
    <li>Low power consumption.</li>
    <li>Suitable for small-scale prototype applications.</li>
</ul>

<hr>

<h2>2. Motor Operation</h2>

<p>The ESP32 controls the servo motor using PWM signals.</p>

<table>
<tr>
<th>Step</th>
<th>Servo Angle (°)</th>
</tr>
<tr><td>1</td><td>60</td></tr>
<tr><td>2</td><td>90</td></tr>
<tr><td>3</td><td>120</td></tr>
<tr><td>4</td><td>90</td></tr>
</table>

<p><strong>Time delay between movements:</strong> 1 s</p>

<p><strong>Angular displacement per step:</strong> 30°</p>

<div class="formula">
Angular Velocity:
<br><br>
ω = θ / t
<br>
ω = 30°/s
<br><br>
or
<br><br>
ω = 0.524 rad/s
</div>

<hr>

<h2>3. Motion Analysis</h2>

<p>The servo motor rotates about a single rotational axis.</p>

<p>Assuming servo horn length = L:</p>

<div class="formula">
X = L cosθ
<br>
Y = L sinθ
<br>
Z = 0
</div>

<h3>Motion Sequence</h3>

<table>
<tr>
<th>Step</th>
<th>Servo Angle (°)</th>
<th>Time (s)</th>
</tr>
<tr><td>1</td><td>60</td><td>1</td></tr>
<tr><td>2</td><td>90</td><td>1</td></tr>
<tr><td>3</td><td>120</td><td>1</td></tr>
<tr><td>4</td><td>90</td><td>1</td></tr>
</table>

<h3>Coordinates for Servo Horn Length = 10 cm</h3>

<table>
<tr>
<th>Angle (°)</th>
<th>X/L</th>
<th>Y/L</th>
<th>Z</th>
</tr>
<tr><td>60</td><td>0.500</td><td>0.866</td><td>0</td></tr>
<tr><td>90</td><td>0.000</td><td>1.000</td><td>0</td></tr>
<tr><td>120</td><td>-0.500</td><td>0.866</td><td>0</td></tr>
<tr><td>90</td><td>0.000</td><td>1.000</td><td>0</td></tr>
</table>

<hr>

<h2>4. Torque Requirement</h2>

<div class="formula">
T = F × r
</div>

<p>Where:</p>
<ul>
    <li>T = Torque</li>
    <li>F = Applied Force</li>
    <li>r = Arm Length</li>
</ul>

<p>The selected servo motor should provide torque greater than the calculated requirement.</p>

<hr>

<h2>5. Adaptor Selection</h2>

<p>No separate adaptor was used in the prototype.</p>

<p>The ESP32 and servo motor were powered using a regulated USB power supply.</p>

<hr>

<h2>6. Conclusion</h2>

<ul>
    <li>Servo motor selected for accurate position control.</li>
    <li>ESP32 provides PWM control through GPIO 26.</li>
    <li>Motion sequence: 60° → 90° → 120° → 90°.</li>
    <li>Angular velocity: 30°/s (0.524 rad/s).</li>
    <li>Motion occurs in the XY plane with zero Z-axis displacement.</li>
    <li>No external adaptor was required for the prototype.</li>
</ul>

</div>

</body>
</html>