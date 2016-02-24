|ID|Sampling|Localize|Navigation|Status|
|---|---|---|---|---|
|1|1D Sampling|1D Localize|1D Navigation|Stable, will be deprecated|
|2|1D Sampling|1D-PDR Localize|1D Navigation|Stable|
|3|2D Sampling|2D Localize (1D projection)|1D Navigation|Testing|
|4|1D Sampling(2D projection)|2D Localize (1D projection)|1D Navigation|Planned|
|5|2D Sampling|2D Localize|2D Navigation|Planned|

Current implementation supports one combination within map.  
Switching between multiple combinations using **2D Localize engine** (3,4,5) is planned.  
All edges are taken into account by a single instance of 2D Localize engine.
