**Loading a single sample**

```supercollider
~b0 = Buffer.read(s, "C:/Users/zeffi/Downloads/samples/breakbeats/bbs4.wav");
~b0.play;
(
SynthDef.new(\playbuf_test, {
	arg amp=1, out=0, buf;
	var sig;
	sig = PlayBuf.ar(1, buf);
	sig = sig * amp;
	Out.ar(out, sig);
	}).add;
)

Synth.new(\playbuf_test, [\buf, ~b0.bufnum]);
```

**Loading a directory of samples into indices**

```sc


```