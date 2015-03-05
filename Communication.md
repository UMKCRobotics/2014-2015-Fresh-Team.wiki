<h4>Sensors</h4>
Since the Udoo's iMX6 is incapable of analog to digital conversion we will be using the Arduino side's SAM3X to read the analog values of the sensors.

<h4>Notice about Requests</h4>
Due to serial restrictions all messages sent to the SAM3X must be terminated a <code>$</code><br />
This is because the serial listener on the SAM3X must wait until the this character is received due to the message being broken in half (or more) on its way over. 

<h3>Requests</h3>
<ul>
<li><code><strong>ReadDistSensor</strong> <i>Sensor</i></code> - Reads an individual distance sensor specified by direction and position of the sensor (F, LF, LB, etc) as described here.</li>
<li><code><strong>FindRHOpening</strong></code> - SAM3X will read in all of the distance sensors and find the next available opening according to the right-hand rule.</li>
<li><code><strong>NotifyOfAngle</strong></code> <i>Angle</i> - SAM3X will use the line sensors to count the number of 90 degree turns the robot completes specified by the argument. The argument is an integer degrees. The integer will be negative if the robot is turning right and positive if the robot is turning left.</li>
</ul>

<h3>Responses</h3>
<ul>
<li><code><strong>AngleReached</strong></code> - Notifies the iMX6 that the robot is finished turning and the motors should turn off.</li>
<li><code><strong>Opening</strong> <i>Direction</i></code> - Informs the iMX6 of where the next opening is.</li>
<li><code><strong>DistSensor</strong> <i>Sensor</i>:<i>Value</i></code> - Responds with the value of a particular distance sensor.</li>
<li><code><strong>LineDetected</strong></code> - SAM3X sends this message when it senses a line beneath the robot.</li>
</ul>