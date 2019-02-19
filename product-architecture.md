# PRODUCT ARCHITECTURE
# OBJECTIVES
1. Compact size
2. Minimum time consumption
3. Movement 
4. Light weight

# WEIGHTAGE FOR OBJECTIVES

|Objectives|Weightage|
|----------|---------|
|Compact size|8|
|Minimum time consumption|10|
|Movement |6|
|Light weight |4|

# PUGH CHART
|Objectives|Weightage|Design idea 1| Design idea 2| Design idea 3| Design idea 4|
|----------|-------------|--------------|--------------|--------------|-------------|
|Compact size|8| + +|  +|-   | datum|
| Minimum time consumption |10|  0|+|-|    datum|
| Movement |6|  +|0|+       |datum|
| Light weight |4|-| +|0|datum|
|+ score|22|22|6|0|
|- score|4|0|18|0|
|Total score|+18|+22|-12|0|

# JUSTIFICATIONS OF PUGH CHART

|Design idea no. 1|Objective|Score given |Justification|
|-----------------|---------|------------|-------------|
| | Compact size|   |      |
| | Minimum time consumption|     |     |
| |Movement |       |        |
| |Light weight|       |         |


|Design idea no. 2|Objective|Score given |Justification|
|-----------------|---------|------------|-------------|
| | Compact size|   |      |
| | Minimum time consumption|     |     |
| |Movement |       |        |
| |Light weight|       |         |


|Design idea no. 3|Objective|Score given |Justification|
|-----------------|---------|------------|-------------|
| | Compact size|   |      |
| | Minimum time consumption|     |     |
| |Movement |       |        |
| |Light weight|       |         |


|Design idea no. 4|Objective|Score given |Justification|
|-----------------|---------|------------|-------------|
| | Compact size|   |      |
| | Minimum time consumption|     |     |
| |Movement |       |        |
| |Light weight|       |         |






Identified Subsystems names

|sl. no|Subsystem name  |
|-----|-----------------|
|01   |Collecting the shoe|
|02   |Receiving the commands|
|03   |Cleaning and polishing the shoe|
|04   |Indicating the completion of work|

Interaction details

|        |Subsystem 01|          |           |
|--------|------------|----------|-----------|   
|        |subsystem 2|subsystem 3|subsystem 4|
|Energy interaction| No | Yes  | No |  
|Data interaction| Yes  | No  | Yes |
|Material interaction|  Yes  | Yes | No |
|spatial interaction| No | Yes | No |

Explanation:Sub system 01
There is data interaction between subsystem 01 and subsystem 02 as there is passing of the commands for further process.
Since there is usage of shoe,there exist material interaction.Between subsystem 01 and 03 supply of power is needed hence there is energy interaction and also there is transfer of liquid polisher for cleaning.Machine indicates the completion of work hence there exist data transaction between system 01 and 04.

| | sub system 02|||
|--|-------------|---|---|
| | sub system 01| sub system 03|sub system 04|
|Energy interaction|No|Yes|No|
|Data interaction|No|Yes|Yes|
|Material interaction|No|No|No|
|Spatial interaction|No|No|No|

Explanation:Sub system 02
There is transfer of energy for the process of cleaning and polishing hence there exists energy interaction between sub system 02 and subsystem 03.Since the commands are passed for the process to start there is data interaction between sub system 02 and 03.When the process is completed the machine indicates the completion of work.Hence there is data interaction between 02 and 04.

| | sub system 03|||
|--|-------------|---|---|
| | sub system 01| sub system 02|sub system 04|
|Energy interaction|No|No|No|
|Data interaction|No|No|Yes|
|Material interaction|Yes|No|No|
|Spatial interaction|Yes|No|No|

Explanation:Sub system 03:
There exists material interaction between sub system 03 and 01 since shoe is a material here,there also exists spatial interaction since the dimensions of the shoe is required.After the completion of work,the machine has to indicate that the process is completed hence there is data interaction between sub system 03 and 04.

| | sub system 04|||
|--|-------------|---|---|
| | sub system 01| sub system 02| sub system 03|
|Energy interaction|No|No|No|
|Data interaction|No|Yes|Yes|
|Material interaction|No|No|No|
|Spatial interaction|No|No|No|

Explanation:Sub system 04:
There exists data interaction between sub system 04 and 02 since the commands are transferred for indicating the completion of work and for the process to start.Also there is data interaction between sub system 04 and 03 since after the shoe is cleaned and polished the machine indicates the completion of work.
