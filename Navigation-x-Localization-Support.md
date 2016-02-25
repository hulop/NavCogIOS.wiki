## Combinations
|Priority|Sampling|Localize|Navigation|Status|
|---|---|---|---|---|
|1|1D|1D|1D|Stable, will be deprecated|
|2|1D|1D-PDR|1D|Stable|
|3|2D|2D (1D projection)|1D|Testing|
|4|2D|2D|2D|Planned|
|5|1D (2D projection)|2D (1D projection)|1D|Planned|

### 1D sampling (2D projection)
edge is placed on 2D map so 1D sampling data can be projected on 2D system.

## Combination switch
Current implementation supports one combination within map.  
Switching between multiple combinations is planned.  

|Priority|Combinations|Description|Dependency|
|---|---|---|---|
|1|3+4|one 2D localize engine with 2D sampling for 1D/2D navigation switch|2D navigation|
|2|2+4|1D-PDR/2D localize engines with 1D/2D sampling for 1D/2D navigation switch|2D navigation<br>1D-PDR/2D localize switch|
|3|3+4+5|one 2D localize engine with 1D/2D sampling for 1D/2D navigation switch|2D navigation<br>1D sampling 2D projection|