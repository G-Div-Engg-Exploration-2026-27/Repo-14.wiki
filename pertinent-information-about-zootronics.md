2. **_**GATHERING PERTINENT INFORMATION**_**

 2.1 **Introduction**

Zootronics is a bio-inspired robotics project that aims to develop a robotic model capable of mimicking selected movements and physical characteristics of a giraffe. The project combines mechanical design, electronics, embedded systems, and programming to reproduce the distinctive features and movements of a giraffe using an engineered prototype.

The design takes inspiration from the giraffe's long neck, four-legged body structure, head movement, and characteristic appearance. By studying the biological structure and movements of a giraffe, suitable mechanical mechanisms and electronic components can be selected to develop a functional robotic model.

The primary objective is to investigate how biological movements can be reproduced using motors, mechanical linkages, and electronic control systems.

 2.2** Biological Study of a Giraffe**

Understanding the anatomy and movement of a giraffe is essential for developing a realistic robotic model.

2.2.1 **Long Neck**

A giraffe has a distinctive long neck that helps it reach vegetation at considerable heights. Its neck also moves in different directions while feeding and observing its surroundings.

Engineering application: A robotic neck can be constructed using lightweight links, joints, and servo motors to reproduce selected neck movements.

2.2.2 **Head Movement**

A giraffe moves its head to observe its surroundings, feed, and interact with its environment.

Engineering application: A small servo motor and a suitable joint mechanism can be used to rotate or tilt the robot's head.

2.2.3 **Four-Legged Structure**

Giraffes have four long legs that support their bodies and enable walking. Their coordinated leg movements provide stability during locomotion.

Engineering application: A four-legged robotic structure can be designed using mechanical linkages and actuators. The movement sequence must be planned carefully to maintain balance.

2.2.4 **Body Structure**

A giraffe has an elongated body supported by four legs, with a long neck extending upward from the front of its body.

Engineering application: A lightweight frame can represent the body and provide mounting points for the neck mechanism, leg mechanisms, battery, and electronic components.

2.2.5 **Characteristic Appearance**

The giraffe's coat has a distinctive pattern of patches, and its head includes features such as ears and ossicones.

Engineering application: These characteristics can be reproduced using a fabricated outer body, printed components, or lightweight decorative materials.

2.3 **Bio-Inspired Robotics**

Bio-inspired robotics involves developing robotic systems based on the structure, movement, or behaviour of living organisms.

Studying biological systems can help engineers develop innovative mechanical structures and movement mechanisms.

For Zootronics, the giraffe provides inspiration for the following robotic features:

A long, articulated neck.
Controlled head rotation and tilting.
A four-legged body structure.
Coordinated leg movements.
A lightweight body frame.
A recognizable giraffe-like external appearance.

The prototype does not need to reproduce every biological feature. Instead, selected features can be implemented according to the project's objectives, budget, and available resources.

2.4 **Existing Technologies and Mechanisms**
2.4.1 **Servo Motors**

Servo motors provide controlled angular movement and are suitable for mechanisms that require positioning.

Possible application: Moving the neck and head to selected angles.

2.4.2 **DC Motors**

DC motors provide rotational motion and can be used in mechanisms that require continuous rotation.

Possible application: Driving a suitable leg mechanism, depending on the selected design.
e
2.4.3 **Mechanical Linkages**

Linkages transfer motion between connected mechanical components. They can convert rotational motion into other types of movement.

Possible application: Coordinating leg movements using a crank-and-linkage arrangement.

2.4.4 **Microcontrollers**

A microcontroller processes programmed instructions and controls connected electronic components.

Arduino-compatible boards and ESP32 boards are possible options for coordinating motor movements.

Possible application: Controlling the neck, head, and leg mechanisms according to a programmed sequence.

2.4.5 Sensors

Sensors can provide information about the robot's surroundings or operating conditions.

Depending on the requirements, possible sensors include ultrasonic distance sensors, infrared sensors, and position-feedback sensors.

Possible application: Detecting nearby obstacles or monitoring selected mechanical positions.

Sensors are optional unless the intended functionality requires them.

2.5 **Preliminary Component Selection**

The following components are possible candidates for the initial design.
|   S no.  |      Component    |         Possible function         |                  Picture                 |
|------|------|------|------|
|1.|Arduino-compatible microcontroller|Coordinates programmed movements|<img width="100" height="100" alt="arduino" src="https://github.com/user-attachments/assets/ea21c94d-fcbc-43ce-b126-136decc4f441" />|
|2.|Servo motors|Controls neck and head postioning|<img width="100" height="100" alt="servo motor" src="https://github.com/user-attachments/assets/e39ed2ba-9015-4718-9e8e-b0bae703bb80" />|
|3.|DC geared motors|Drives selected mechanical mechanisms|<img width="100" height="100" alt="dc geared motor" src="https://github.com/user-attachments/assets/16652fcf-dc69-41ef-baa9-c02d85791a79" />|
|4.|lightweight chassis|Controls compatible DC motors|<img width="100" height="100" alt="Screenshot 2026-10-22 191336" src="https://github.com/user-attachments/assets/5993d214-6de0-4ce3-8ac8-2c91691131bf" />|
|5.|Mechanical linkages|Transfers motion to the legs to simulate walking|<img width="100" height="100" alt="bar linkages" src="https://github.com/user-attachments/assets/f506a3fd-2364-4beb-a715-65d77289573e" />|
|6.|Motor driver|Controls the speed and direction of compatible DC motors|<img width="100" height="100" alt="driver motor" src="https://github.com/user-attachments/assets/cd59b18a-0bd9-4102-a2b6-db92d4dbd457" />|
|7.|Rechargable Battery|Supplies electrical power to the robot|<img width="100" height="100" alt="battery" src="https://github.com/user-attachments/assets/097c0cbc-f615-4871-b325-bd4f367bbf8a" />|
|8.|Voltage Regulator|Provides a suitable voltage to components when required|<img width="100" height="100" alt="voltage regulator" src="https://github.com/user-attachments/assets/87a357c4-0ed8-4946-874d-cd730af4a94c" />|
|9.|Ultrasonic Sensor(HC-SR04)|Detects nearby obstacles|<img width="100" height="100" alt="ultrasonic sensor" src="https://github.com/user-attachments/assets/15b666a7-c081-4590-bbac-e1f70facbe2b" />|
|10.|Jumper wires|Connects electronic components|<img width="100" height="100" alt="jumper wires" src="https://github.com/user-attachments/assets/52f01e38-cc30-471d-a31f-f18f2ef430cb" />|
|11.|Breadboard|Supports circuit assembly and electrical connections|<img width="100" height="100" alt="breadboard" src="https://github.com/user-attachments/assets/61c623e1-1337-4f3d-803b-e9f23ff429a5" />|
|12.|3D-Printed parts|Forms the giraffe's body,neck,head and legs|<img width="100" height="100" alt="Screenshot 2026-10-22 192206" src="https://github.com/user-attachments/assets/42ea96db-ad95-4e2a-a814-9e1e08838fa2" />|
|13.|on/off switch|Turns the robot's power supply on and off|<img width="100" height="100" alt="Screenshot 2026-10-22 193240" src="https://github.com/user-attachments/assets/ad111324-da3b-4c24-8c51-09f9629d860c" />|
|14.|Screws,Nuts and Fasteners|Holds the mechanical parts together|<img width="100" height="100" alt="screws and nuts" src="https://github.com/user-attachments/assets/abd9959f-594f-414b-8b22-b5de1b648457" />|













