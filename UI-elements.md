## UI elements

* [Knob](#knob)
* [Horizontal Slider](#hslider)
* [Vertical Slider](#vslider)
* [Pop Up Menu](#popup)
* [Recorder/Sample Browser](#recorder)
* [ADSR Envelope](#env_adsr)

The UI element is the element, which specified in the field `ui` of a parameter Dictionary.

Each element has fields:

`align:` `Symbol` **(optional)**

`\left`, `\center`, `\right`. If not specified `\center` will be used.

`type:` `Symbol` **(required)**

Defines what kind of UI will be used. There are extra-options for some of the types of UI.

Bellow is a list of all the available UI elements with their options.

#### `\knob`

A knob or a "rotary slider". The `spec` in the parent parameter object is required for this element.

```supercollider
spec: \unipolar,
ui: (
  align: \left,
  type: \knob
)
```

#### `\hslider`

A horizontal slider. The `spec` in the parent parameter object is required for this element.

```supercollider
spec: \bipolar,
ui: (
  align: \right,
  type: \hslider
)
```

#### `\vslider`

A vertical slider. The `spec` in the parent parameter object is required for this element.

```supercollider
spec: \freq,
ui: (
  type: \vslider
)
```

#### `\popup`

A pop up menu. The `spec` is not required.

This element require additional field `items:` `Array`. Where each item is an object with a `name:` `String` and `value:` `Function`, which will be evaluated and assigned on initialization.

```supercollider
type: \popup,
items: [
  (
    name: "Rectangle",
    value: {
      var buffer, signal;
      var bufSize = 8192;
      buffer = Buffer.alloc(Server.default, bufSize, 1);
      signal = Signal.rectWindow(bufSize);
      buffer.loadCollection(signal);

      // return
      buffer.bufnum;
    }
  ),
  (
    name: "Hanning",
    value: {
      var buffer, signal;
      var bufSize = 8192;
      buffer = Buffer.alloc(Server.default, bufSize, 1);
      signal = Signal.hanningWindow(bufSize);
      buffer.loadCollection(signal);

      // return
      buffer.bufnum;
    }
  )
]
```

#### \recorder

A sample recorder and browser. The `spec` is not required.

To use this element with a SynthDef, you have to define the argument as an array with two elements:

```supercollider
SynthDef("recorder_example", {arg bufnum = #[0, 0];
  var output = PlayBuf(
                        1, 
                        // index 0 is important here, because the recorder
                        // returns value as an array, where:
                        // [
                        //  /* the number of the buffer */,
                        //  /* the path to the audio file */
                        // ]
                        bufnum[0],
                        doneAction: 2
                      );
  Out.ar(0, output!2);
});
```

To define a value for a preset with this element, use a path to an audio file:

```supercollider
presets: [
  (
    name: "Default",
    isFactory: true,
    values: (
      bufnum: "path/to/audio/file"
    )
  )
]
```

#### \env_adsr 

An ADSR envelope editor. The `spec` is not required.

The element returns array, where:

```supercollider
[
  /*attack time*/, 
  /*decay time*/,
  /*sustain amp*/, 
  /*release time*/, 
  /*attack curve*/,
  /*decay curve*/,
  /*release curve*/
]
```

Note that you also have to define the argument as an array. For example:

```supercollider
SynthDef("env_example", {arg env = #[0.1, 0.1, 1, 0.5, 0, 0, 0], gate = 1, freq;
  var envelope = EnvGen.kr(Env.adsr(env[0], env[1], env[2], env[3], 1, env[4..6]), gate, doneAction: 2);
  var sin = SinOsc.ar(freq, 0, envelope);

  Out.ar(0, sin!2);
});
```