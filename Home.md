**Welcome to the ECE387-Basic-Chip-Peripheral-Interfacing wiki!**

**What is an Ultrasonic Range Sensor?**

My chip interfacing project utilized an HC-SR04 ultrasonic range sensor. The HC-SR04 provides 2cm to 400cm of non contact measurement functionality with a ranging accuracy that can reach up to 3mm. So basically, it measures distance. Which can stop objects from crashing and colliding. The sensor works by using two ultrasonic transducers. One acts as a transmitter which converts electrical signal into 40 KHz of ultrasonic sound pulses. Then, the receiver listens for the transmitted pulses, and if it receives them, it produces an output pulse whose width can be used to determine the distance the pulse travelled. 


**How did I assemble my project?**

On my project, I used an HC-SR04, an LCD, a potentiometer, a breadboard, some wires, and an AtMega328p. The potentiometer helps control the brightness of the LCD as it displays the distance given from the ultrasonic sensor. I used a Styrofoam block as my object that the ultrasonic range sensor was measuring. I then used a ruler, in centimeters, to measure the real distance the object was from the sensor, to make sure it corresponded with the reading on the LCD. 


**Links**

Here is a link to a photo of my schematic- https://content.instructables.com/ORIG/FTO/EH0I/IADRDYMW/FTOEH0IIADRDYMW.png?auto=webp&fit=bounds&frame=1&height=1024&width=1024 (please note that I added a potentiometer)

Here is a YouTube like to my project's demo- https://youtu.be/fbzekVAF6TM


**Explanation of video**

First, the object is placed 6cm from the sensor, and you can see the LCD displays the distance as 6cm. Then, I move the object to 10cm away, so the LCD reads 10cm. I then move it to 15cm, and lastly back up to 4cm away. 


