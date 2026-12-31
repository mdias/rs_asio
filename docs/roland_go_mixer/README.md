# Roland GO:MIXER (ASIO4ALL v2)

A user reported successful guitar input detection in Rocksmith 2014 on Windows using the GO:MIXER through ASIO4ALL v2. Playback was kept on a separate USB speaker through WASAPI.

Only guitar input detection was confirmed; the microphone and keyboard inputs were not tested separately.

Enable the GO:MIXER input endpoint in the ASIO4ALL control panel. To keep playback on a separate device, leave the GO:MIXER output endpoint disabled and use a blank `[Asio.Output]` driver with `EnableWasapiOutputs=1`.

Example input configuration:

```ini
[Config]
EnableWasapiOutputs=1
EnableWasapiInputs=0
EnableAsio=1

[Asio.Output]
Driver=

[Asio.Input.0]
Driver=ASIO4ALL v2
Channel=0
```

The GO:MIXER sends a stereo mix of its physical inputs over USB; its microphone, guitar, and keyboard inputs are not exposed as separate channels to RS_ASIO. `Channel=0` selects one side of that stereo signal, not a physical input.
