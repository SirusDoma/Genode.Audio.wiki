# Creating and Playing `Sound`
In this section we will load and then play the loaded `Sound`.  
We'll also introduce `BufferMode` to optimize your program memory and cpu cost as well as the latency of the audio.

## Loading Sound
Unlike previous version, you will not instantiate `Sound` object directly instead, `SoundSystem` will act as a factory class of `Sound` object. In order to load the `Sound`, use `LoadSound` method:

```c# 
    // This will load the sound with Sample as the Buffer Mode
    Sound sfx = SoundSystem.Instance.LoadSound("orchestral.wav");

    // This one will stream instead of as a sample
    Sound music = SoundSystem.Instance.LoadSound("orchestral.ogg", BufferMode.Stream);

    // You can also load the sound from an array of bytes that hold audio binary data
    byte[] sampleData = ... // load from the source
    Sound soundFromBytes = SoundSystem.Instance.LoadSound(sampleData, BufferMode.Sample);

    // Or any kind of stream
    FileStream fileStream = ... // load file stream
    Sound soundFromFileStream = SoundSystem.Instance.LoadSound(fileStream, BufferMode.Stream);
```

The `Sound` object hold audio samples, it has 3 options to load `Sound` object, this will allow you to load from file, an array of audio bytes and `Stream`. `BufferMode` represents how audio samples should be loaded, there's 2 `BufferMode` available to use:

1. `Sample`  
This is default `BufferMode` if no `BufferMode` specified. The system will load, decompress or decode whole audio data directly into memory at load time. This will reduce CPU utilization but may cause high memory usage and higher latency compared Stream mode.  
Use this for small audio sample (e.g: Sound FX).

2. `Stream`  
System will load audio data at runtime and stream it from provided source (e.g: disk). This will reduce memory usage and latency but may cause higher CPU utilization due to streaming process compared to Sample mode.  
Use this for large audio sample (e.g: Background Music)

In order to achieve low latency when playing the `Sound`, it is encouraged to select proper `BufferMode` when loading the `Sound` object.

## Playing Sound

After the `Sound` object is loaded, you can play, pause and stop the audio by using `Play()`, `Pause()` and `Stop()` method respectively. Here's the example how to play the loaded `Sound` object:  

```c#
    // Play music!
    SoundChannel channel = SoundSystem.Instance.Play(music);
```  

When playing the `Sound`, you will retrieve a `SoundChannel` object as the return. `Sound` object itself only hold audio samples, think of it as extended of an array of bytes that contain audio samples.  

`SoundChannel` in other hand, represents a playing `Sound` which has audio properties that you can retrieve and modify at runtime such as `Volume`, `Pitch,` `Looping`, etc. In order to pause or stop sound, you will need to pass the corresponding `SoundChannel` instance:

```c#
    // Now, to pause the music, use Pause()
    SoundSystem.Instance.Pause(channel);

    // To resume, call Play() against the paused SoundChannel
    SoundSystem.Instance.Play(channel);

    // To stop the audio, call Stop
    SoundSystem.Instance.Stop(channel);
```

This will allow you to play multiple instances of `Sound` object and will save you from load time / streaming process by using same instance of `Sound`.

## Modify Audio Properties
After `SoundChannel` instance is obtained, you can modify it's properties.  
Here's the example of codes that modify all available properties of `SoundChannel`:

```c#
    // 50% Volume
    channel.Volume = 50f;

    // 200% Pitch
    channel.Pitch = 2.0f;

    // Position of Sound will stay remain at same position of listener in 3D plane
    channel.RelativeToListener = false;

    // Set the Minimum Distance: the maximum distance to be closest to the listener, which it is heard at its maximum volume.
    channel.MinimumDistance = 3f;

    // Set an attenuation factor: a multiplicative factor which makes the sound more or less loud according to its distance from the listener.
    channel.Attenuation = 5f;

    // Set the 3D Position of the sound in 3D Plane.
    channel.Position = new System.Numerics.Vector3(1, 2, 3);

    // The sound will loop.
    channel.IsLooping = true;

    // Seek to 0:34
    channel.PlayingOffset = TimeSpan.FromSeconds(34);

     // Retrieve Sound Length, in Seconds
    Console.WriteLine(channel.Duration.TotalSeconds);
```

## Clean up

After you finish with the `Sound` and `SoundChannel`, it is recommended that you dispose `Sound` object but **NOT** `SoundChannel`! You still have the control to dispose them however.  

Internally, `SoundSystem` will attempt to recycle unused audio resources, this allow the playback to save memory and cpu usage and overcome `Sound` instancing problem.

More about Clean Up, click [here](https://github.com/SirusDoma/Genode.Audio/wiki/Getting-Started-%5C-Clean-Up).