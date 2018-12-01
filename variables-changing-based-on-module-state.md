Main code should periodically check buffer of serial port communicating with module to catch any event sent from module which define module state(by calling BT.getNextEventFromBT()), here is list of variables and available values and that they mean.

# Avalaible variables

 - BTState
 - HFPState
 - A2DPState
 - AVRCPState
 - CallState
 - MusicState
 - PowerState
 - Audio
 - AutoAnswer
 - AutoConnect

# Getting variable value

All of these variables are accessible from main code:

```c
OVC3860 BT(&swSerial, 5);
BT.BTState
BT.HFPState
BT.A2DPState
BT.AVRCPState
BT.CallState
BT.MusicState
BT.PowerState
BT.Audio
BT.AutoAnswer
BT.AutoConnect
```

# Allowed values
## State of BT module (variable: BTState)

 - Discoverable 
 - Listening
 - Disconnected
 - Connected
 - SPPopened
 - SPPclosed
 - ConfigMode

## State of HFPS (variable: HFPState)

 - Disconnected
 - Connected
 - Ready
 - Connecting
 - OutgoingCall
 - IncomingCall
 - OngoingCall

## State A2DP (variable: A2DPState)

 - Ready
 - Initializing
 - SignallingActive
 - Connected
 - Streaming

## State AVRCP (variable: AVRCPState)

 - Ready
 - Connecting
 - Connected

## State of Call (variable: CallState)

 - IncomingCall
 - OngoingCall
 - OutgoingCall
 - PhoneHangUp

## State of Music (variable: MusicState)

 - FastForwarding
 - Idle
 - Playing
 - Rewinding

## State of Power (variable: PowerState)

 - Off
 - On

## State of Audio (variable: Audi0)

 - ASR_16000
 - ASR_32000
 - ASR_44100
 - ASR_44800
 - CodecClosed
 - ConfigError
 - PhoneCall

## Configuration of auto answer (variable: AutoAnswer)

 - Off
 - On

## Configuration of auto config (variable: AutoConnect)

 - Off
 - On