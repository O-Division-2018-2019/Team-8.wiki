# POST POLISHING

### Building phase

Building phase of sprint 3 involves post polishing.Where an airblower is 
fixed to clean the compartment dirt which gets deposited after completing 
the prepolishing and polishing phases.A 12V air blower is used for this
purpose.We are using Bluetooth module to carry out this task and a LED bulb 
is used to indicate the completion of entire process.
 
### Fabrication plan 

The airblower is fixed using a two-way insulating tape and programmed as shown below.
We have used a two channel relay to run the air blower.This relay has been cased.

### Program

void setup

{

Serial.begin(9600);

pinmode(5,OUTPUT);

pinmode(6,OUTPUT);

}

void loop

{

int data==Serial.read()

if (data==1)

{

difgitalwrite(5,HIGH);

digitalwrite(6,LOW);

}

### Interaction aspect details

There is data interaction between the air blower and bluetooth. When the button 
is pressed a data is passed which will switch the blower in on phase.

### Functionality Test Report

When we press the blower button the air blower starts to blow the air.
This was submitted on ......