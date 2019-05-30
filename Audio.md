# Getting Started
The audio manager is helpful if you are attempting to play sound or music to the users audio devices. The manager is actually quite simple. There are more functions then listed here, you can access them in the [api](https://github.com/NocturnalWisp/Tynted-Engine/wiki/AudioManager-Class).

### Loading
To load an audio file into memory you utilize one function called LoadAudio. Do this inside your games initialize method.
```csharp
//audioName is the name of the audio when you attempt to access it.
//short is a boolean to define if it is a short piece that can be played off the ram, 
//    otherwise it is streamed from the file.
//loop is a boolean to determine if it should loop or not.
AudioManager.LoadAudio(filePathWithExtension, audioName, short, loop);
```

### Playing and Pausing
You can play and pause an audio piece if you have it's name.
```csharp
//Play audio.
AudioManager.PlayAudio(audioName, loop);
//Stop audio.
AudioManager.StopAudio(audioName);
```

# Conclusion
The AudioManager class is helpful to playing audio for your user. You can load things often in the initialize function in your game/scene, then you play and stop whenever you like.