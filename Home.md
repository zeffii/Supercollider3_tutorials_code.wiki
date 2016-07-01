Welcome to the Supercollider3_tutorials_code wiki!

```supercollider

// inside a SynthDef      
      // sig   some multi-channel signal.2..3.4..5..6..etc channels.
      sig = sig * amp;
      sig = Splay.ar(sig) * 0.5;  // mix down to 2 channels, stereo.
      Out.ar(0, sig);  // send the sig to the out ugen, stereo channel to start at output bus 0.


```