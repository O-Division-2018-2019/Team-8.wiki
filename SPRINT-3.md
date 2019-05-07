# POST POLISHING

### Building phase

Building phase of sprint 3 involves post polishing.Where an airblower is 
fixed to clean the compartment dirt which gets deposited after completing 
the prepolishing and polishing phases.A 12V air blower is used for this
purpose.We are using Bluetooth module to carry out this task and a LED bulb 
is used to indicate the completion of entire process.
 
### Fabrication plan 

|SL no|Part|Off-the shelf part|custom-made or hand crafted part|Type of Material|Fabrication process if needed|Approximate time needed for fabrication|
|-----|---|---|---|---|---|----|
|1.|Polishing brush rollers|--|custom-made|synthetic paint brushes|fixing to rod|60 mins|
|2.|DC motor|yes|--|metal shaft and plastic body|fixing it to the rod with the help of nylon pipe|30 mins|
|3.|Jumper wires|yes|--|metal and alloy|connections|30 mins|
|4.|Micro-controller(arduino mega AT2560)|yes|--|pcb|connections|30 mins|
|5.|Bread board|yes|--|hard fibre|connections|30 mins|
|6.|bevel gears|--|custom-made|plastic fibre|fixing them to rod and arranging them at 90 degrees|10 mins|

### Program

void setup

{

Serial.begin(9600);

pinmode(9,OUTPUT);

pinmode(10,OUTPUT);

pinmode(11,OUTPUT)

}

void loop

{

int data==Serial.read()

if (data==3)

{

difgitalwrite(9,HIGH);

digitalwrite(10,LOW);

digitalWrite(11,HIGH);

}

}

### Interaction aspect details

There is data interaction between the air blower and bluetooth. When the button 
is pressed a data is passed which will switch the blower in on phase.

### Functionality Test Report

When we press the blower button the air blower starts to blow the air.
This was submitted on ......