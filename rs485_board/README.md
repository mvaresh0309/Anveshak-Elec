## Screenshots

### Schematic
![Schematic](images/schematic.png)

### PCB Layout
![PCB Layout](images/pcb-layout.png)

### 3D View
![3D View](images/3d.png)




## DataSheet Table(Welp not a table but ye..)

### Job of every pin(ik its long coz im just copypasting the notes i took while studyin)

– Pin 1: This Pin is labelled as R and it stands for Receiver Output. Its job
is to send the data received from the RS-485 bus to the microcontroller. It
is usually connected to the MCU’s UART RX Pin. Pretty much, it takes the
complex differential signals received on Pins 6 and 7(insert the meme) and
converts them into 0 and 5V digital signals which can be understood by the
microcontroller.

– Pin 2: This Pin is labelled as RE(bar on top) and it stands for Receiver En-
able. Its job is controlling whether the reciever circuitry in the IC is active
or not. When RE is low, the receiver circuitry becomes active and the differ-
ential signals arriving through A and B are converted into digital outputs at
R to be sent to the microcontroller. When its high, the reciever is disabled.
Well..picture it like this! The Pin 6 and Pin 7 receive some differential input
from the bus. IF AND ONLY IF the RE is low, the internal receiver circuit
will fire up, convert the differential signals into digital logic and sends that to
R which will further be sent to the MCU.

– Pin 4 : This Pin is labelled as D and it stands for Driver Input. Its job is to
receive the digital data from the microcontroller that needs to be transmitted
over the RS-485 Bus. Usually connected to the MCU’s UART TX Pin. D
only carries the ordinary digital logical data but the INTERNAL DRIVER
creates the differential bus signals. So like, the Microcontroller’s TX sends
the digital data and the D accepts the digital data from the MCU and the
internal driver circuitry will convert them to differential signals(provided the
DE is HIGH) which then will be sent to Pins 6 and 7(A and B).

– Pin 3: This Pin is labelled as DE and it stands for Driver Enable. Similar to
RE Bar, its job is controlling whether the internal driver circuitry is enabled
or not. As opposed to RE Bar, The internal driver circuitry is enabled WHEN
DE IS HIGH. When DE is LOW, it doesn’t matter whether D recieves data
from the MCU or not and nothing will be sent to the RS-485 Bus

– Pins 5 and 8: Pin 5 is labelled as GND and as the name suggests it is ground
whose job is to serve as the local ground reference. It is connected to the
common ground of the overall circuit usually. Pin 8 is labelled as VCC which
is the power supply whose job is to supply the electrical power required by
the internal driver and receiver circuits of the SN65HVD82.

– Pins 6 and 7: These Pins are Lablled as A(6) and B(7). They are the dif-
ferential bus terminals which together form the half duplex RS-485 comms
interface. When the IC is transmitting, A and B acts as outputs from the
internal driver and when IC is receiving, A and B acts as inputs to the inter-
nal reciever. Two wires are used as the receiver calculates only the difference n the voltages between these two wires for noise reduction and electrostatic
discharge(ESD) protection.


### Allowed Supply Voltage Range of VCC

The allowed supply voltage range of VCC is 4.5V to 5.5V as per the data sheet
page number 4 but the absolute maximum ratings are -0.5V to 7V as per Page 3

### Is DE active high or low? Is RE(bar)?

DE is active High while RE bar is active low. Their functions has been explained
in detail by me in the 1st question!



### Decoupling Capacitor Value and Where it Goes?

The Decoupling capacitor value is 100nF and it is a ceramic capacitor located
as close to the supply pins(VCC ans ground) as possible and between VCC
and the ground. That is, close to Pin 8 between Pin 8 and Pin 5 of the
SN65HVD82. They should be close to supply pins because longer PCB tracks
will introduce additional resistance and inductance which willn make it hard
for the capacitor to respond well to the rapid current demands.

### Termination Resistor value used on an RS-485 Bus
– The terminator resistor value used is 120 ohms which is what is mentioned in
Page 14 of the data sheet as its value must match the characteristic impedance
Zo of the bus cable.
– 120ohm is the Zo for a proper RS-485 cable as per the data sheet.

### Package Name and Body Size
– The Package name is SOIC(8) as per the first page of the datasheet
– The body size is 4.90mm x 3.91mm as per the first page of the data sheet.


### Land Pattern: pad size, pitch and row spacing

– The pad size is 1.5mm x 0.6mm which is visible in page 31 in the top left stuff
where it says 8X[1.55] and 8X[0.6] in the diagram.

– The pitch is 1.27mm wich is labelled in the same page as 6X[1.27]

– Row spacing is 5.4mm which is labelled in the bottom center of the diagram
in the same page.




## Think about these

### Many boards connect DE and RE together to one MCU pin. Using the function tables, explain why this works.

– DE when HIGH means its active and the Driver is enabled. RE when low
means its active and the Receiver is enabled for functioning.

– Many boards connect these to the same GPIO pin in a mcu because both
pins have opposite enable polarities. DE is active HIGH in nature whereas
RE bar is active LOW in nature. This difference in nature of these two pins
can be used to find the direction in which the communication happens(from
MCU to Bus or from Bus to MCU).

– When the shared GPIO is high, DE becomes HIGH enabling the internal
driver circuitry to function and at that same time RE bar would be HIGH
which would disable the receiver circuitry which is what we want. Our goal
is to make sure both the driver and receiver circuitry dont work at the same
time right.

– When the shared GPIO is LOW, DE becomes LOW and RE becomes LOW
enabling the receiver circuitry to work and puts the transceiver into reception
mode.

– Therefore, connecting both pins to one MCU GPIO allows a single control
signal to switch the transceiver between transmission and reception modes,
eliminating the need for two separate control GPIOs.


### What does R output when the bus cable is upnlugged?
R must output HIGH when the bus in unplugged as per Page 10 sec 8.3.1 of the
datasheet to prevent the receiver output from becoming indeterminate when no
valid differential signal is present on the bus.

### The R pin swings up to almost VCC (5V). Is it safe to connect directly to anESP32 pin, which runs at 3.3V? (Do not fix it on this board; just know the answer.)
Directly connecting R to an ESP32 GPIO is unsafe as the input voltage may exceed
the safe electrical limits and might potentially damage that pin. The transceiver’s
5V output can exceed the 3.3v voltage limit of the GPIO


### Why a decoupling capacitor?

– A Decoupling capacitor is a capacitor connected between an IC’s VCC and the
ground and is kept closer to the VCC. The main purpose of the decoupling
capacitor is to maintain a stable supply voltage by providing local charge
for suddent current demands and helps compensate for the resistance and
inductions in the PCB tracks.

– These decoupling capacitors are kept close to the VCC..reason i already ex-
plained in another question so ye.