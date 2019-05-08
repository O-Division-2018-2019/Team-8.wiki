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
|3.|Dust collecting tray|--|hand made| metal sheet|bending and shaping|25 mins|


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

### Interaction phase

| | sub system 03||
|--|-------------|---|
| | sub system 01| sub system 02|
|Energy interaction|No|No|
|Data interaction|No|No|
|Material interaction|Yes|No|
|Spatial interaction|Yes|No|

# Explanation:Sub system 03:
There exists material interaction between sub system 03 and 01 since shoe is a material here,there also exists spatial interaction since the dimensions of the shoe is required.After the completion of work the machine has to indicate the completion of work hence there exists data interaction between sub system 03 and 02.


## 3-dimensional diagram

![Screenshot (64)](https://user-images.githubusercontent.com/47130873/54864925-f7812000-4d83-11e9-9370-63aa876cd8bc.png)

# Built sub-system 3

![air](https://user-images.githubusercontent.com/47130828/57348442-b302e580-7173-11e9-8f76-68800abad51d.jpg)


![led](https://user-images.githubusercontent.com/47130828/57348448-b5653f80-7173-11e9-890e-a43360f85a4c.jpg)