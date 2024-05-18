
ECE484 Final Individual Project Proposal

Introduction:
My group and I will be creating a custom Mario themed pinball machine using a cardboard frame. This pinball machine will feature various pre-built and custom components using 3D printers. For our project, I will be focusing on utilizing an IR remote to control the flippers and making a goalie that offers a two-player feature.

### Final Individual Project Components:

Flippers:

The flippers are 3D printed and use car lock actuators to move them. The actuators are connected to a L298N motor driver and a Arduino Uno to control them. A IR sensor is used with this to control which actuator is activated based on which button is pressed. When a button is pressed, the IR remote sends a unique signal to the receiver for the Arduino to control. In our project's case, the top left button activates the left flipper and the top right button activates the right flipper. You must wait for the flipper to retract before you can send a signal again so timing is key to succeed. The schematic below shows how to connect an actuator to the L298N and to the Arduino (Excluding the second one and the IR receiver). The second actuator can be wired similar to the first (using in3, in4, and enB on the L298N) and the IR receiver can be connected to any digital pin. 

The reason why I went with using the IR remote instead of the normally having buttons on each side is to make a pinball machine that people with disabilities can use if they are unable to use a standard pinball machine. Rather than having to get right up to it, you can operate it from a distance and only have to use two buttons on the remote to make operating it simple.

![actuator](https://github.com/gartneb3/IR_Remote/assets/158392727/365bf028-a1b8-4947-8042-cde9a166f753)

The photo below shows what parts are used for assembling this component and where it was placed on the pinball machine.

![right](https://github.com/gartneb3/IR_Remote/assets/158392727/40cf3ae3-18c5-4ef5-b835-8dfd7c7e72ff)

Goalie:

The goalie mechanism will be controlled by a laptop or Raspberry Pi an Arduino, and a servo for a two-player game experience. The servo will move the goalie left and right to block the ball's path, adding an extra challenge to the gameplay. The servo is controlled by the laptop or Raspberry Pi (we used the laptop for ours) and Arduino. The Laptop in this example runs a python script that uses machine learning to preform facial detection. One the second player's face is identified, it converts the camera's coordinates of the player's face into servo positions. That data is then sent through serial communication to the Arduino, which then controls the servo's movement. In return, the servo swivels to mimic the movements of the second player on the camera. You will need an extra power supply for the goalie. This can be done using a 4 AA battery case and a mini breadboard. You will need to wire the VCC and ground pins of the servo to the mini breadboard along with the VCC and ground of the power supply. You then will take another ground wire and connect it with one of the ground pins on the Arduino. The signal wire can be on any PWM pin on the Arduino.

![Servo](https://github.com/gartneb3/IR_Remote/assets/158392727/3cb29210-9609-4292-874a-1a23e8bfb7d4)

The photo below shows what parts are used for assembling this component and where it was placed on the pinball machine.

![labeedback](https://github.com/gartneb3/IR_Remote/assets/158392727/12829bd8-59ae-4a15-9bf4-2241d63ab2e3)

### Obstacles and Solutions:
Obstacles included getting the servo to move similarly to how the second player's head moves and controlling the actuators with an IR remote without overheating the L298N motor driver. Mimicking the second player's head movement was achieved by measuring the normal distance between the camera and the player. Once getting that measurement, I modified the Arduino code to increase or decrease its servo angle by a specific percentage depending on the values it received from the python script. The actuators were overheating due to the delay function in the Arduino code being too long. Once the delays were decreased and the actuators were shut off faster, the L298N motor driver no longer overheated.

### Final Design:

Front:
![front](https://github.com/eicherbe/ECE484Pinball/assets/158392727/f0bcfc37-6f0f-44ed-b8a9-68a068c0b579)

Left:
![Left](https://github.com/eicherbe/ECE484Pinball/assets/158392727/9914f21f-2944-4e3b-81ba-9cab97b92670)

Right:
![right](https://github.com/eicherbe/ECE484Pinball/assets/158392727/059c40ab-c2ea-4b48-a64d-041d40068572)

Back:
![back](https://github.com/eicherbe/ECE484Pinball/assets/158392727/ace9c805-a728-41f0-9e03-5fa2059e9993)

Video Demonstration:
[Link To Demo](https://www.youtube.com/watch?v=Ql-Cu-7Gxs4)
