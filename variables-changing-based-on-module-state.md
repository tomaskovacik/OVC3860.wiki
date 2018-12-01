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

All of these variables are accessible from main code, check [code](https://github.com/tomaskovacik/OVC3860/blob/master/examples/OVC3860/OVC3860.ino#L469) in example folder:

```c
OVC3860 BT(&swSerial, 5);

  if (BTState != BT.BTState) {
    printBTState();
    BTState = BT.BTState;
  }

  if (CallState != BT.CallState) {
    printCallState();
    CallState = BT.CallState;
  }

  if (MusicState != BT.MusicState) {
    printMusicState();
    MusicState = BT.MusicState;
  }

  if (PowerState != BT.PowerState) {
    printPowerState();
    PowerState = BT.PowerState;
  }

  if (Audio != BT.Audio) {
    printAudio();
    Audio = BT.Audio;
  }

  if (AutoConnect != BT.AutoConnect) {
    printAutoConnect();
    AutoConnect = BT.AutoConnect;
  }

  if (AutoAnswer != BT.AutoAnswer) {
    printAutoAnswer();
    AutoAnswer = BT.AutoAnswer;
  }

  if (HFPState != BT.HFPState) {
    printHFPState();
    HFPState = BT.HFPState;
  }

  if (A2DPState != BT.A2DPState) {
    printA2DPState();
    A2DPState = BT.A2DPState;
  }

  if (AVRCPState != BT.AVRCPState) {
    printAVRCPState();
    AVRCPState = BT.AVRCPState;
  }

  if (volume != BT.volume) {
    Serial.print("Volume: "); Serial.println(BT.volume);
    volume = BT.volume;
}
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