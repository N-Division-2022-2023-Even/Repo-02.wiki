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
![:x](https://drive.google.com/file/d/1Lsta9rSAj9rlTptYDw6fb_ACQ0e6WLF_/view?usp=share_link)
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
|1.|Scan Id card|||||
|2.|Scan Fingerprint|||||
|3.|Choose the product|||||
|4.|Choose the quantity|||||
|5.|Display the product and quantity|||||
|6.|Release the product |||||