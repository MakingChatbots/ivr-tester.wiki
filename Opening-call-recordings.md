These instructions use [Audacity](https://www.audacityteam.org/).

## Opening a call

1. Import from Raw Audio
2. Audio Spec
    * Encoding: U-Law
    * Byte-order: Little-endian
    * Channels: 1 Channel (Mono)
    * Sample Rate: 8000Hz

## Creating DTMF tones

1. Create new Audacity project
2. Set the Project Rate (Hz) to 8000 - located bottom left of the main window
3. Generate > DTMF Tones...
    1. Options
        * Amplitude (0.1): 0.4
        * Duration: 200ms
        * Tone/silence ratio: 41.4%
    2. OK
4. File > Export > Export Audio...
    1. File type: Other Uncompressed files
        * Header: RAW (header-less)
        * Encoding: U-Law 
