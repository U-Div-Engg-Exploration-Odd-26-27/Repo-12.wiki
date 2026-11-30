<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Compact Semi-Automatic Compost-Making Machine</h1>
<p>Our conceptual design is a compact, semi-automatic compost-making machine that converts biodegradable kitchen and garden waste into compost efficiently. The machine is intended to be affordable, easy to operate, and suitable for homes, hostels, and small institutions.</p>
<h2>Basic Concept</h2>
<p>Organic Waste → Hopper → Shredding/Mixing → Composting Chamber → Aeration &amp; Moisture Control → Compost Collection</p>
<h2>Main Parts and Their Functions</h2>

Component | Function
-- | --
Hopper | Used to add biodegradable waste into the machine
Shredder Blades | Cut the waste into smaller pieces to speed up decomposition
Motor | Provides mechanical power for shredding and mixing
Composting Chamber | Holds the organic waste during decomposition
Mixing Mechanism | Mixes the waste and promotes uniform decomposition
Aeration System | Provides the oxygen required for aerobic decomposition
Moisture Sensor | Monitors the moisture level inside the chamber
Temperature Sensor | Monitors the composting temperature
Weight Sensor | Measures the load and displays it on the screen to ensure the maximum load the motor can handle is not exceeded
ESP32 Microcontroller | Processes sensor data and controls the system
Battery/Power Supply | Provides electrical power
Compost Outlet | Allows the finished compost to be collected


<h2>Conceptual Working</h2>
<ol>
<li>Waste is inserted through the hopper.</li>
<li>The waste is shredded into smaller pieces.</li>
<li>The shredded material enters the composting chamber.</li>
<li>The mixing mechanism periodically mixes and aerates the material.</li>
<li>Sensors monitor the temperature and moisture levels.</li>
<li>Based on these conditions, the system assists with mixing and aeration to maintain suitable composting conditions.</li>
<li>After decomposition, the finished compost is removed through the outlet.</li>
</ol>
<h2>Design Objective</h2>
<p>To develop a compact, low-cost, and user-friendly machine that reduces biodegradable waste and converts it into useful organic compost.</p>
<h2>Code</h2>
<p><code>compost_machine.c</code> is a C program that simulates the control logic.</p>
<pre><code>gcc compost_machine.c -o compost_machine
./compost_machine
</code></pre></body></html><!--EndFragment-->
</body>
</html>