# Clean Up

It is recommended for the consumer to clean up the resources once one or more audio resources is no longer needed by the program. Almost every object that provided by the engine can be disposed via `Dispose()` method, thought, there's important notes to keep in mind during cleaning up the resources:

## Disposing `Sound`

`Sound` contain audio samples, either decoded or streamed this object hold the most expensive resource in the engine. You can dispose the object once it no longer in use. However, you must aware that none of any `SoundChannel` using this instance of `Sound` object, all channels must be stopped before disposing associated `Sound` object.  

Otherwise, it may lead undefined behavior or crash.

## Disposing `SoundChannel`

Now, it is **NOT** recommended to dispose `SoundChannel` even after you don't use them. `SoundChannel` hold native audio handle, this native handle can only exists up to 256 instances. Therefore, the playback will try to create this native handle when playing the `Sound` object, however, if any of `SoundChannel` is stopped, the engine will try to "swap" this native handle for newly played `SoundChannel` object, this save memory and cpu usage as creating / destroying native handle is expensive operation.

Rather than creating on play and destroying on stop, the engine decide to pool the native handle instead. This also known as Pool Design Pattern.

## Disposing `SoundSystem`

You can dispose `SoundSystem` singleton `Instance` by calling `SoundSystem.Instance.Dispose()`, be aware that you won't be able to instantiate `SoundSystem` again or reinitialize them. Only dispose the `SoundSystem` when audio is no longer required by the application or upon exiting the application / game.  

Once `SoundSystem` disposed, the pool of native handles will be disposed as well.