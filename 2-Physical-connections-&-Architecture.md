The connection between the Raspberry PI and the 433Mhz receptor has been followed from this blog:
* [Link1](http://rsppi.blogspot.com.es/2013/08/comunicacion-por-rf-433mhz-desde.html)
* [Link2](https://www.princetronics.com/how-to-read-433-mhz-codes-w-raspberry-pi-433-mhz-receiver/)
 
The physical connection as you can see is pretty easy and cheap if you have a Raspberry PI at home. Just buying the receptor and a pair of cables you could connect by yourself:
![](http://1.bp.blogspot.com/-yFPLxBv-FRs/UheZJd3WXXI/AAAAAAAAD3Y/jIgZZqdY6ho/s1600/esquema-emisor.png)

In our case, we're going to use the pin:  
> ****Physical pin 13****

> ****BCM pin 27****

> Wiring Pi pin 2

> BCM pin 21 on Rev 1 ( very early ) Pi

Into the _433.py script we should check it out in order to see it at the end of the script: 

> **RX=27**

If you want to change for another one you have to change the _433.py script also.

In order to learn a little bit more about GPIO ports in Raspberry PI you could visit the next interactive web to discover more about all the GPIO ports:
* [GPIO Ports RaspberryPI](https://pinout.xyz/pinout/pin13_gpio27)

Regarding the physical installation of AlkAlarm system, the idea is try to cover your home sites with 433Mhz generic sensors (PIR, doors, hum, etc..) and connect them to the AlkAlarm System in order to be detected by the Raspberry with Alkalarm software installed.
For instance, you could draw your house and the collocation of them keeping in mind that maybe 12-15m of distance will be far enough to be detected by the receptor.



