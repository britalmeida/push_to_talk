# Push To Talk

Convenient recording of scratch dialog in Blender's VSE.

![Screenshot showing record button and created audio strip](docs/strip_and_button.png)

## Usage

In the `Sequencer` header click `Start Recording` to capture your microphone's audio and click again to finish.

Please account for some latency in starting the recording (less than a second).

### Configuration

<img src="docs/panel.png" alt="Recoding configuration panel UI" height="121px"/>


#### Audio files
Recordings are stored as WAV files called `temp_dialog_%TIME%` next to the .blend file, with options to choose another location and name scheme.

#### Microphone
If there is more than one microphone available, a specific one can be selected in the recording configuration panel.


## Installing

### Requirements
- **`ffmpeg`** (Windows and Linux). See [instructions for Windows](https://www.geeksforgeeks.org/how-to-install-ffmpeg-on-windows/).
- **`arecord`** (Linux only). It is part of the `alsa-utils` package.


### Installing as Extension

Note: this add-on is not on [extensions.blender.org](https://extensions.blender.org) because it requires dependencies.

1. Download the [latest extension release from GitHub](https://github.com/britalmeida/push_to_talk/releases).
2. `Drag&drop` the ZIP into Blender.


### Updating

1. Download and drag&drop a new ZIP into Blender.  
   Newer versions of an extension can simply be installed on top without needing to manually delete the previous version.

### Compatibility

| Blender Version | Status      |
|-----------------|-------------|
| 5.3+            | Supported   |
| 4.5 & 5.2 LTS   | Supported   |
| 4.1 and older   | Unsupported |


## Development

Push to Talk was initially made for recording temp dialog for [Sprite Fright](https://studio.blender.org/projects/sprite-fright/) at Blender Studio.  
It has since gotten improvements and support for microphone recording on all platforms.  

This add-on is considered stable, with no plans for future development.  
We do address bugs and questions, the add-on is actively maintained.  
Contributions and feedback are very welcome.

Blender is looking to implement audio recording as core functionality.  
Eventually the functionality from this add-on will be in Blender out-of-the box with no add-on needed.  
Push to Talk will then be archived for use as is in older Blender versions.  
Until the rewrite as core functionality, this add-on continues to be maintained.  
[Get involved in the Voiceover project](https://projects.blender.org/blender/blender/issues/153779).  

And as always!
[Support Blender development 🧡](https://fund.blender.org/)
