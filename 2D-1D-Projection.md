Results of [2D Localization Mode](Localization-Mode) will be projected on an edge when the app is in [1D Navigation Mode](Navigation-Mode). (The current NavCog runs in this mode, as of 2016/02/24)

**2D localization is still working in 2D internally.** A wrapper localizer projects the result from 2D localizer on an edge.

```
NavCog UI
---^---
2D-1D projection localizer
---^---
blelocpp 2D localizer
```

If [2D Navigation Mode](Navigation-Mode) is implemented, the wrapper should handle it.  

|Navigation Mode|Projection|
|---|---|
|1D|Yes|
|2D|No|

### 1D-PDR implementation
1D-PDR uses blelocpp 2D localizer having model only for an edge.
The result of blelocpp is in 2D and is projected on the edge.

### Planned implementation change
Current 1D-PDR implementation (one instance for one edge) is not appropriate for detecting whether user take wrong-way.  
**All 1D edges should be projected into one big 2D area and managed by one blelocpp instance including pure 2D area.**  

