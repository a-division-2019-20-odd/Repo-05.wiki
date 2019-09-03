COMPONENTS THAT MIGHT BE USED
S.NO	COMPONENTS	WORKING PRINCIPLE	LINKS
1	ARDUINO UNO	Microcontroller based on Tmega328	https://www.amazon.in/Uno-ATmega328P-Compatible-ATMEGA16U2-Arduino/dp/B015C7SC5U/ref=sr_1_4?s=industrial&ie=UTF8&qid=1535393454&sr=1-4&keywords=Arduino

2	DC Motors	Whenever current carrying conductor is placed in a magnetic field it experiences mechanical force	https://www.amazon.in/NTL-National-Multipurpose-Brushed-Applications/dp/B01FW9IHN0/ref=sr_1_4?s=industrial&ie=UTF8&qid=1535393549&sr=1-4&keywords=dc+motors

3	Lead-Acid Batteries	Redox Reactions	-
4	Metal/Plastic Base	-	-
5	Insulated Wires	-	-
6	Plastics for outer body	-	-
7	IR Sensor	works on the wavelength of Infrared rays	-
8	Two Channel Relay	Electromagnetic Induction and attractin	-
9	Servo Motor	Servo-Mechanism	-
10	Ultrasonic Sensors	works on wavelength of ultrasonic waves	-
11	Linear Actuators	Inclined Plane	-
Brief Description of the Components
1.Servo Motors

                 Basic Servo Motor[3]
The servo motor is usually a simple DC motor controlled for specific angular rotation with the help of additional servomechanism (a typical closed-loop feedback control system).The main reason behind using a servo is that it provides angular precision, i.e. it will only rotate as much we want and then stop and wait for next signal to take further action. The servo motor is unlike a standard electric motor which starts turning as when we apply power to it, and the rotation continues until we switch off the power.
These Motors can certainly be used in the Tail part of the scorpion where it decides the amount of rotation of the tail. Also it can be used in front Pincers(front legs).
2.IR Sensors
  IR Sensor as object detector4
The IR Sensors can be used as an object detector so that our scorpion bot could sense the obstacles around it. The basic concept of an Infrared Sensor which is used as Obstacle detector is to transmit an infrared signal, this infrared signal bounces from the surface of an object and the signal is received at the infrared receiver.There are five basic elements used in a typical infrared detection system: an infrared source, a transmission medium, optical component, infrared detectors or receivers and signal processing. Infrared lasers and Infrared LED’s of specific wavelength can be used as infrared sources. The three main types of media used for infrared transmission are vacuum, atmosphere and optical fibers.
3.Ultrasonic Sensors
  Ultrasonic Sensors5
As the name indicates, ultrasonic sensors measure distance by using ultrasonic waves. The sensor head emits an ultrasonic wave and receives the wave reflected back from the target. Ultrasonic Sensors measure the distance to the target by measuring the time between the emission and reception.The distance can be calculated with the following formula: Distance L = 1/2 × T × C where L is the distance, T is the time between the emission and reception, and C is the sonic speed. (The value is multiplied by 1/2 because T is the time for go-and-return distance.)
4.Springs
For the pincers(front alligator mouth like tentacle) springs could be used so that the mechanism of the pincers is completed.The springs can provide the suspension to the whole scorpion model. The spring could be used at the joint of legs so that it would give a realistic feeling.
5.Arduino
 Arduino UNO6
Arduino is an open source computer hardware and software company, project, and user community that designs and manufactures single-board microcontrollers and microcontroller kits for building digital devices and interactive objects that can sense and control objects in the physical and digital world.Arduino board designs use a variety of microprocessors and controllers. The boards are equipped with sets of digital and analog input/output (I/O) pins that may be interfaced to various expansion boards or Breadboards (shields) and other circuits. The boards feature serial communications interfaces, including Universal Serial Bus (USB) on some models, which are also used for loading programs from personal computers. The microcontrollers are typically programmed using a dialect of features from the programming languages C and C++.
6.Linear Actuators
 Linear Actuators7
Robots make use of actuators of all types to create motion. You'll find robotic systems that use actuators for arm control, head control, leg control and any other appendage that needs to interact with its environment. As robots become more advanced, we are seeing actuators in use for lip and eye control. While larger, standard actuators are used for larger parts, smaller mini-linear actuators or micro-actuators can be used for head, neck, eye and lip movements.Electric mini-linear actuators are the most economical choice for robotics engineers and hobbyists building their own robots. Long-term costs are significantly reduced. Over a two year period, electric mini-linear actuators can function up to 80% more efficiently than pneumatic or hydraulic alternatives.
7.Lead-Acid Battery/SLA battery
 
                       Lead-Acid Battery[8]
The SLA batteries are the cheapest option for high capacity. They require almost no maintenance for several years and can undergo a thousand of charge and discharge cycles until the discharge is no more than 30% of their capacity. In addition, the SLA batteries can output tons of current and are easy to charge. These batteries are widely available in low-cost.
8.Two Channel Relay
 
                      Two Channel Relay[9]
The relay module is an electrically operated switch that allows you to turn on or off a circuit using voltage and/or current much higher than a microcontroller could handle. There is no connection between the low voltage circuit operated by the microcontroller and the high power circuit. The relay protects each circuit from each other.
OBSERVATIONS FOR THE PROJECTS
S.NO.	OBSERVATIONS	SOURCE
1	The part of the scorpion that stings, could be made out of waste syringe-end.	https://www.bing.com/images/search?view=detailV2&ccid=PrNJiZ8L&id=F3642A35086C2A446961737EB76B28D04A91AE0F&thid=OIP.PrNJiZ8LlOtPBKfXjPWgSwHaE7&mediaurl=https%3A%2F%2Fs-media-cache-ak0.pinimg.com%2F736x%2Fec%2F58%2F11%2Fec5811378c51e4cc32e782cedacafb17.jpg&exph=490&expw=736&q=diy%20scorpion%20robot&simid=608017932543919718&selectedindex=136&mode=overlay&adlt=demote&shtp=GetUrl&shid=f46395e2-6d73-4088-82c7-7e6367d42dca&form=EX0023&shth=OSH.fwsLCehvcJOetEzWY9s7rw

2	All the legs need not to be given a separate DC motor. But instead a single DC motor can be used with a ligament that connects all the legs on one side of scorpion[COUPLING ROD MECHANISM]	Team Discussion
3	The official Arduino mobile app can be used to program the scorpion which is a lot simpler and easier to work on.	https://create.arduino.cc/

4	Since Arduino has 6 outputs, it can be alone used as a brain of the Scorpion.	https://store.arduino.cc/usa/arduino-pro-mini

5	We can certainly use IR Sensors to detect enemy presence or to detect the obstacles.	https://www.electronicshub.org/ir-sensor/

Estimated Cost
S.No.	COMPONENT	COST(Rs)
1	Arduino UNO	600
2	IR Sensors	100
3	Outer Body & Misclleaneous	1500
4	DC Motors/DC Geared/Servo Motors	700
5	Lead Acid Battery	530
6	Two Channel Relay	220
7	Ultrasonic Sensor	200
	Total	3850
On an estimated basis the cost the model would be nearly Rs.3850 to Rs.4500, which is affordable not only for the museums but also for the schools or colleges.
REFERENCES:
Webpages:
Servo Motors: Site: https://www.electrical4u.com/what-is-servo-motor/
Date of edit: Monday 21st ,2018
linear Actuators: site: https://www.actuatorzone.com/blog/about-actuators/types-robotic-linear-actuators/
https://en.wikipedia.org/wiki/Coupling_rod
Date of edit: march 6,2014
Admin: Progressive automation 
IR Sensors: Site: https://www.electronicshub.org/ir-sensor/
admin:electronics hub
Battery: Site: https://www.engineersgarage.com/article/choosing-battery-robots
By: Hari prassath K
Ultrasonic Sensor: Site: https://www.keyence.com/ss/products/sensor/sensorbasics/ultrasonic/info/
admin:sensor basics
Two channel Relay: Site: http://www.fecegypt.com/uploads/dataSheet/1480848003_2_channel_5v_10a_relay_module.pdf
https://www.asme.org/engineering-topics/articles/robotics/bots-and-bugs-in-harmony,br> Date of edit: december 2017
By: Micheal Abrams, ASME.org
