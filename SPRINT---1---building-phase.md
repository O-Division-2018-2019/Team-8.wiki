# Building phase
# Pre-polishing
# Fabrication plan
|Part|Off-the shelf part|custom-made/hand crafted part|Type of Material|Fabrication process needed|Approximate time needed for fabrication|
|--|--|--|--|--|--|
|DC motor |yes|--|--|fixing|30 min|
|Bristle brush roller|--|hand made|bristle mats|cutting and fixing|1 hour|
|Bevel gear|yes|--|fibre|fi



# Interaction aspect details

|        |Subsystem 1 |          |          
|--------|------------|----------|
|        |subsystem 2 |subsystem 3|
|Energy interaction| No | Yes  |   
|Data interaction| Yes  | No  | 
|Material interaction|  Yes  | Yes | 
|spatial interaction| No | Yes | 

# Explanation: 
There is data interaction between subsystem 01 and subsystem 02 as there is passing of the commands for further process.
Since there is usage of shoe,there exist material interaction.Between subsystem 01 and 03 supply of power is needed hence there is energy interaction and also there is transfer of liquid polisher for cleaning.Since the dimensions of the shoe are considered there exists spatial interaction between sub system 01 and 03.



# Program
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

}

# 3-D diagram
![](https://user-images.githubusercontent.com/47130873/54864574-20eb7d00-4d7f-11e9-90b4-bcca3d40b9b4.png)

