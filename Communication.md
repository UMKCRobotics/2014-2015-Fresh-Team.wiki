<h2>Distance Sensors</h2>
Since the Udoo's iMX6 is incapable of analog to digital conversion we will be using the Arduino side's SAM3X to read the analog values of the distance sensors.

<h3>Requests</h3>
<ul>
<li><strong>ReadDistSensor</strong> <i>Sensor</i> - Reads an individual distance sensor specified by direction and position of the sensor (F, LF, LB, etc) as described here.</li>
<li><strong>FindRHOpening</strong> <i></i> - SAM3X will read in all of the distance sensors and find the next available opening according to the right-hand rule.</li>
<li><strong>NotifyOfAngle</strong> <i>Angle</i> - SAM3X will use the line sensors to count the number of 90 degree turns the robot completes specified by the argument. The argument is an integer degrees. The integer will be negative if the robot is turning right and positive if the robot is turning left.</li>
</ul>

<h3>Responses</h3>
<ul>
<li><strong>AngleReached</strong> - Notifies the iMX6 that the robot is finished turning and the motors should turn off.</li>
<li><strong>Opening</strong> <i>Direction</i> - Informs the iMX6 of where the next opening is.</li>
<li><strong>DistSensor</strong> <i>Sensor</i> : <i>Value</i> - Responds with the value of a particular distance sensor.</li>
</ul>