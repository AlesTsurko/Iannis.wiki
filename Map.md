* [API](#api)
* [UI](#ui)

## API

Inside of the code block, the next parameters available as instances of [NamedControls](http://doc.sccode.org/Classes/NamedControl.html):

`\selfvalue` — the value of the modulated parameter;

`\selfnote` — the note of the current synth voice (in Hz!);

`\selfvelocity` — the velocity of the current synth voice (a normalized value from `0` to `1`); 

`\selfgate` — note On/Off state (`1` for "on" and `0` for "off").

#### Example:
```supercollider
\selfvalue.kr + SinOsc.kr(\selfnote.kr, 0, \selfvelocity.kr);
```

## UI

To define a UI in a map, the DSL is used.

UI specific code should be placed inside of a multiline comment. The syntax is very simple:

```supercollider
/*
<prow>
LFO Frequency: freq 0.1 30 exp 0 1 Hz
*/
```

`<prow>` — a parameter row. At least one `<prow>` is required, but you can use as many as you need.

After a `<prow>`, you define your parameters, where:

#### `<Parameter Name>`: `<parameter key>` `<ControlSpec>`

##### `<Parameter Name>` 
is optional. If you'd like to define a parameter without a name:

`<parameter key>` `<ControlSpec>`

##### `<parameter key>` 
is a key, that you can access in your code via a [NamedControl](http://doc.sccode.org/Classes/NamedControl.html).

##### `<ControlSpec>` 
parameters for a [ControlSpec](http://doc.sccode.org/Classes/ControlSpec.html). If you'll not define it, the default parameters will be used. You can omit some parameters in `ControlSpec`, but they should be placed in order:

```
minval maxval warp step default units
```

`minval`    The minimum value of the range.

`maxval`    The maximum value of the range.

`warp`      a symbol (e.g. `lin` or `exponential`: Default value is `lin`) or a float.

`step`      The smallest possible increment.

`default`   The default value.

`units`     The units, e.g. `hz`.

#### Example:

```supercollider
/*
<prow>
LFO Frequency: freq 0.01 30 exp 0 10 Hz
amp
*/

SinOsc.kr(\freq.kr, 0, \amp.kr);
```