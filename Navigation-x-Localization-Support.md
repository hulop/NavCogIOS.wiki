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
|1|3+4|no localize switch (2D localize)<br>one sampling type (2D sampling)<br>navigation switch (1D/2D navigation)|1D/2D navigation switch|
|2|2+4|localize switch (1D-PDR localize-1D sampling, 2D localize-2D sampling)<br>navigation switch (1D/2D navigation)|1D/2D navigation switch<br>1D-PDR/2D localize switch|
|3|3+4+5|no localize switch (2D localize)<br>two sampling type (1D/2D sampling)<br>navigation switch (1D/2D navigation)|1D/2D navigation switch<br>1D sampling - 2D projection|