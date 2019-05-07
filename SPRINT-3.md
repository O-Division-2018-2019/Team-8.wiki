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
|1.|Air blower |Yes|---|plastic body |fixing in the compartment |20 mins|
|2.|LED light |yes|--|Metal and glass |fixing on the clamp |10 mins|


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

| | sub system 03||
|--|-------------|---|
| | sub system 01| sub system 02|
|Energy interaction|No|No|
|Data interaction|No|No|
|Material interaction|Yes|No|
|Spatial interaction|Yes|No|

# Explanation:Sub system 02
There is transfer of energy for the process of cleaning and polishing hence there exists energy interaction between sub system 02 and subsystem 03.Since the commands are passed for the process to start there is data interaction between sub system 02 and 03.

## 3-dimensional diagram

![Screenshot (64)](https://user-images.githubusercontent.com/47130873/54864925-f7812000-4d83-11e9-9370-63aa876cd8bc.png)