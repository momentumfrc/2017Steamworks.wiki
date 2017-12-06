# Light strings on the Robot
Using NeoPixels on the robot can make for great bling.  The problem is that the critical timing requirements for sending NeoPixel data makes them impossible to connect directly to the RoboRIO.  An Arduino (or equiv) is required to act as a go-between.

One of the most common ways to connect an Arduino to the RoboRIO is via the I2C bus.  This bus uses a 2-wire communication protcol (1 bit each of clock and data) and can send individual or small groups of bytes at a rate of 100Kbps (roughly 10KBps).  This means you can update about 2400 pixels per second, which is too slow for animation using more than about 30 pixels.

Driving large numbers of pixels will require the Arduino to be smarter than just a simple repeater of bytes.  It will have to offload some of the computing from the RoboRIO in order to avoid the I2C communication bottleneck.

Two obvious choices that come out of this are:
1. Have the Arduino do all the work and the RoboRIO simply picks from a preset collection of patterns.
1. Have the Arduino provide some acceleration abilities, like step and repeat.  This keeps the main pattern generation on the RoboRIO where it is easier to edit, but reduces the total data sent between the two processors.

## Step and Repeat Protocol
The Step and Repeat Protocol requires the use of data packets sent between the RoboRIO and Arduino.  These packets must have the following characteristics:
* Smaller than 32 bytes per packet in order to meet the Wire library writeBulk restriction.
* A reserved byte sequence that re-synchronize the byte stream.

### Packet Structure

| Command byte | Data Bytes | Description |
| --- | --- | ---|
| 0x00 | 8 bytes of 0xff | Resync frame.  Send before each frame of animation. |
| 0x01 | \<empty\> | Display frame on NeoPixels. |
| 0x02 | Pixel address ; RGB value | Set single pixel color at pixel address. |
| 0x03 | Start address ; RGB value ; Length | Set "Length" pixels starting at "Start address". |
| 0x04 | Start address ; RGB value ; Length ; Stride | Set "Length" pixels starting at "Start address", repeat pattern every "Stride" pixels. |