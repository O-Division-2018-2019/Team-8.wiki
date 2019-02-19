# CONCEPTUAL DESIGN


# PROBLEM DEFINITION 

As per the client's need ,a shoe polishing machine is to be prepared that is compact and is of light weight. The machine can be moved either by a handle (or) wheels. And the machine should consume minimum amount of time to polish a pair of shoe. The machine should be easily and freely movable. The machine must stop automatically after polishing. The machine should have an arrangement to clean the dust of shoes before polishing and blink once the polishing is completed and must be able to clean the compartment dirt too.

# LIST OF INPUT AND OUTPUT OF THE AUTOMATIC SHOE POLISHING MACHINE

| Input        | Output             |
|--------------|--------------------|
|power supply  |vibrations and heat |
|liquid polish |polishes the shoes  |
|shoe          |cleaned and polished|

# REPRESENTATION OF BLACK BOX MODEL

![img_20190217_132249](https://user-images.githubusercontent.com/47132090/52910460-a8942680-32bd-11e9-9e37-1daed9107b5b.jpg)

# LIST OF THE FUNCTIONS

![img_20190217_132504](https://user-images.githubusercontent.com/47132090/52910486-06287300-32be-11e9-9b75-71e2986a50bc.jpg)

# TABLE OF USERS AND SYSTEM INTERACTION

1. Movement of machine

| Steps|User actions|Machine actions|
|------|------------|---------------|
|01| lifting | |
| | | moved from one place to another|
|  02  | pushing||
| | | easily transferable |

2. Pre-polishing actions

| Steps|User actions|Machine actions|
|------|------------|---------------|
|1.surface cleaning | place shoe|
|  | |sense shoe |
|                 |           |clean shoe|
|2.sole cleaning  |       |  |
|  |  | start bristle brushing|
|                 |           |remove sole dirt|

3. Polishing actions

| Steps|User actions|Machine actions|
|------|------------|---------------|
|polishing| |sense cleaned shoes|
|    |    | extract liquid polish|
|     |    | sets wheel rotation|
|    |  | polish|

4. Post-polishing actions

| Steps|User actions|Machine actions|
|------|------------|---------------|
|notify|  | |
| | |indicates completion of polishing|
| |  | stops wheel rotation|
|clean cabinet dirt|remove placed shoe| |
| | |cleans cabinet dirt|


# FUNCTIONAL TREE REPRESENTATION

![screenshot 4](https://user-images.githubusercontent.com/47130873/52914080-10f8fd00-32ea-11e9-866d-729ea09d61f4.png)

# GLASS  BOX REPRESENTATION

![screenshot 6](https://user-images.githubusercontent.com/47130873/52985566-6df3d080-341a-11e9-81b0-96fcda141b0b.png)


# MORPHOLOGICAL CHART

![img_20190217_135207](https://user-images.githubusercontent.com/47132090/52910793-9cf72e80-32c2-11e9-92c9-1328d2159078.jpg)

![img_20190217_144017](https://user-images.githubusercontent.com/47132090/52910801-bb5d2a00-32c2-11e9-8613-0d59e0ae9ec8.jpg)

# CONCEPTUAL DESIGN 1

![screenshot 9](https://user-images.githubusercontent.com/47130873/52986258-27ec3c00-341d-11e9-8479-c27a116a098c.png)

# CONCEPTUAL DESIGN 2

![screenshot 12](https://user-images.githubusercontent.com/47130873/52986571-017ad080-341e-11e9-9c74-aeb899a67a5a.png)

# CONCEPTUAL DESIGN 3

![screenshot 15](https://user-images.githubusercontent.com/47130873/52986790-d47aed80-341e-11e9-985b-2ae2c7cb8d1b.png)

# CONCEPTUAL DESIGN 4

![screenshot 18](https://user-images.githubusercontent.com/47130873/52987641-f6c23a80-3421-11e9-9ce3-5b37c715fa16.png)
