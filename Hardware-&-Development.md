# Initial Development

Planning which components we needed to create an automatic watering system was the first step of the project. We decided on a system that would use a water pump to push water through a silicone tube and deliver water directly to the plant. Since our ESP32 microcontroller could only supply a maximum of 5V and limited current to the pump, we needed a separate power supply for the pump. This power supply also needed to be switched on and off by a 5V control signal from the ESP32. To achieve this, we planned to use an N-channel MOSFET as an electronic switch, allowing the ESP32 to control the pump without powering it directly.

Some crucial data we needed to sustain the automatic watering system is soil misture and weight. To effectively manage the soil moisture data, we planned to use four capcitive moisture sensor. We also planned to build our own weighing scale by connecting four single point full bridge load cells (for stability) to a HX711, which can convert analog data from the load cells to digital data, which the ESP32 is able to read. 

## List of components used
Arduino ESP32 (30 pin usbc cp2102)
Mosfet IRLB3034
Waterpump 12V
osv...


## Sourcing Components

With these basic requirements in mind, we began putting together a shopping list. Many of the more niche electronic components we needed are difficult to find in physical stores in Norway, and can be relatively expensive when they are available. Luckily, Sophia's parents were travelling to China, which meant we could order components online and have them delivered to their hotel. They could then bring the components back with them when they returned to Norway.

While waiting for the components to arrive, we continued developing our circuit design and gradually gained a better understanding of how the different components would work together. During this period, we also began developing the website for the project. However, since the development of the website is already documented through our Git commit history, we will not go into much detail about it here.

When the components finally arrived, we quickly discovered that we had forgotten to order a few important parts. Fortunately, we were able to use our school's workshop to access some of the components we needed, as well as soldering equipment and other tools. We still had to purchase a few additional parts from electronic stores in Norway, but we now had enough equipment to begin experimenting.

## First Hardware Tests

We started by testing our components individually. After some initial troubleshooting, we successfully got an ESP32 programmed and communicating with our setup, adjusted our stepdown LM2596S for 12V to 5V, as well as a working water pump. From there, we began experimenting with the MOSFET circuit. After a few hours of testing and tinkering, we finally achieved some significant progress.

Our first successful circuit was a small breadboard setup in which the ESP32 controlled an LED by opening and closing the MOSFET's gate. While the LED could obviously have been powered directly from the ESP32 since it requires very little power, this setup allowed us to test the exact principle we would later use with the water pump as the load. The MOSFET would allow the ESP32 to control a separate, higher-power circuit without having to supply the pump's current itself.

https://drive.google.com/file/d/1OBC-25yn-ZAibAx18RgC033jKNTSOrjW/edit

We documented these experiments and the progress we made through videos throughout the process.

## Power Supply

Later, we managed to power the ESP32 using an LM2596S step-down converter, converting 12V from the main power supply down to 5V. This allowed both the ESP32 and the pump to operate from the same 12V power source while receiving the appropriate voltage for their respective requirements.

https://drive.google.com/file/d/1ozN4UhjnBocOFv0UI0XhMWv5OfByC4O6/edit


Around the same time, we finalized our circuit design using the digital circuit simulator **Cirkit Designer** rather than continuing to draw the circuit on paper. This gave us a clearer overview of the complete circuit and allowed us to verify how the different components would be connected before continuing with the physical build.

https://app.cirkitdesigner.com/project/c923b2f2-73cb-4442-8baf-17d70bb1825f

## Building the weighing scale
Before building the actual weighing scale, we wanted to build a prototype with a single load cell; not only 