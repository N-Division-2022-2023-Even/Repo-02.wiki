# 3.1 Establishing Functions
|Sl. No.|Functions from User Perspective|Functions from Designer perspective|
|-------|-------------------------------|-----------------------------------|
|1.|It should sell stationary products.|Machine should sell the products.|
|2.|Machine should sell 4 to 5 stationary objects.|Machine should sell 4 to 5 products.|
|3.|Machine should vend more than one object at a time.|Machine should vend more than one objects.|
|4.|Machine should scan the ID.|Machine will scan the RF ID and will pass the values to the sd card.|
|5.|Machine should be completly automatic with no human interface.|The machine will compute the amount and generate the bill automatally.|
|6.|Machine should be advertising the owner.|The display will show all the products avaliable in the machine.|
|7.|Machine should place the required product.|At the end the object will be placed automatically.|

# 3.2 Function Tree
![:x](https://user-images.githubusercontent.com/130546715/236126081-b8b0e1cc-fbea-4b63-a1d6-c517fc31285d.png)

# 3.3 Function Clustering
## Sub-Systems Identified
|Sl. No.|Sub-System|
|-------|----------|
|1.|Advertise|
|2.|Validate & Vend|
|3.|Billing|

## Interaction b/w Sub-Systems
|Sub-System 1|Sub-System 2|Sub-System 3|
|------------|------------|------------|
|**Spatial**|yes|yes|
|**Data**|yes|no|
|**Material**|no|no|

|Sub-System 2|Sub-System 1|Sub-System 3|
|------------|------------|------------|
|**Spatial**|yes|yes|
|**Data**|yes|yes|
|**Material**|no|no|

|Sub-System 3|Sub-System 1|Sub-System 2|
|------------|------------|------------|
|**Spatial**|yes|yes|
|**Data**|no|yes|
|**Material**|no|no|

# 3.4 Morphological Chart
|Sl. No.|Sub-Functions|Means-1|Means-2|Means-3|Means-4|
|-------|-------------|-------|-------|-------|-------|
|1.|**Scan Id card**|IR Sensor|RF ID Sensor|Proximity Sensor||
|2.|**Scan Fingerprint**|Fingerprint Scanner||||
|3.|**Choose the product**|3*3 Keypad|4*3 Keypad|4*4 Keypad|3*4 Keypad|
|4.|**Choose the quantity**|3*3 Keypad|4*3 Keypad|4*4 Keypad|3*4 Keypad|
|5.|**Display the product and quantity**|16*2 LCD|20*4 LCD|4.5inch TFT|5inch TFT|
|6.|**Release the product**|Spring|Rotating rack|Push Spring|Twist Rack|
|7.|**Upload the data to SD Card**|SD card Reader|SD Card Module|||