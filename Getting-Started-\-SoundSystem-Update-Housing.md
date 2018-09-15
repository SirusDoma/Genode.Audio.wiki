# SoundSystem Update Housing

In Sound extensive application or games, you will have a lot of `Sound` and `SoundChannel` live and playing simultaneously. The problem may occur during playing or streaming one of these audio channel due to overlapping audio instances, memory corruption, disposed resources, etc.

Therefore to get rid this defective audio instances, you will have to call `SoundSystem.Instance.Update` regularly at specific interval (e.g: every 100ms). `Update` method accept the delta time, which is the interval between the last `Update` call in milliseconds.  

If you're unsure about the interval, pass `0` as the argument.