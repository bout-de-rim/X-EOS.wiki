This Wiki page documents the structure and usage of the JSON configuration files for our two primary agents: EOS and XTouch.

### EOS OSC Mappings (`eos_osc_mappings.json`)

This configuration file holds the Open Sound Control (OSC) mappings that correspond to EOS semantics.

```json
{
    "faders": {
        "fader1": "/eos/path/for/fader1",
        ...
    },
    "encoders": {
        "encoder1": {
            "rotate": "/eos/path/for/encoder1/rotate",
            ...
        },
        ...
    },
    "keys": {
        "LIVE": "/eos/user/1/key/LIVE",
        ...
    },
    ...
}
```

#### Fields:

- **faders**: Mappings corresponding to the faders' OSC paths in EOS.
- **encoders**: Contains multiple actions for each encoder, such as `rotate`.
- **keys**: Direct mappings from EOS key names to their OSC paths.

### XTouch MIDI Mappings (`xtouch_midi_mappings.json`)

This configuration file contains MIDI mappings specific to the XTouch controller, primarily adhering to the Mackie Control Universal (MCU) protocol.

```json
{
    "faders": {
        "fader1": {"type": "CC", "value": 0},
        ...
    },
    "encoders": {
        "encoder1": {
            "rotate": {"type": "CC", "value": 16},
            ...
        },
        ...
    },
    "keys": {
        "LIVE": {"type": "NoteOn", "value": 58},
        ...
    },
    ...
}
```

#### Fields:

- **type**: Refers to the type of MIDI message (e.g., "NoteOn", "NoteOff", "CC").
- **value**: Represents the identifier for the MIDI message type.

### Usage

1. Modify the desired JSON configuration file based on your OSC or MIDI requirements.
2. Ensure that the JSON file is located in the correct directory (typically alongside the main software).
3. Restart the software to load the new configuration.

### Tips

- Use a JSON validation tool to ensure that your configuration file has the correct syntax.
- Always keep a backup of your configuration files to prevent accidental data loss.
