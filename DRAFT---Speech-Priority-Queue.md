[issue #7](https://github.com/hulop/NavCogIOS/issues/7)

> We have a problem now where someone walking quickly can miss things as instructions are spoken over each other. We should create a priority queue to speak different utterances. Obviously some things should always be spoken immediately and preempt the rest of the queue. How should we handle the utterance that is preempted? Should we resume?

### Announce type
|Type|Description|
|---|---|
|Timely|should be spoken immediately because user need to take an action by the announce|
|Warning|should be spoken certainly before user reached the point|
|Informative|help user to prepare for walking ("100m and turn right"), surrounding info., and so on|
