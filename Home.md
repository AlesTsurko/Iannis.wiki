## The documentation is not finished.

To construct SynthDefs UI Iannis uses its metadata. Here are the possible fields.

### `type:` `Symbol` (required)

The SynthDef type. Can be `\synth` or `\effect`

### `name:` `String` (required)

The showing name of the SynthDef. Can be different from the name of the SynthDef itself.

### `name:` `String` (required)

Reversed domain plus the name of the synth. For example: `"by.alestsurko.synth"`

### `author:` `String` (required)

Your name.

### `site:` `String` (optional)

Your website address.

### `description:` `String` (optional)

Description of the SynthDef.

### `ui:` `Dictionary` **(required)**

The SynthDef's UI.

The only possible parameter for now is a Dictionary with a field `pages`. 

```supercollider
ui: (
  pages: []
)
```

### `pages:` `Array` (required)

Tabbed view, where each page is a tab. At least one page is required.

```supercollider
pages: [
  (
    name: "OSC 1",
    groups: []
  ),
  (
    name: "OSC 2",
    groups: []
  )
]
```

The page Dictionary has fields:

`name:` `String` **(optional)**

The page name.

`groups:` `Array` **(required)**

### `groups:` `Array`

A group is a dictionary. The possible fields are:

`name:` `String` **(optional)**

The group name.

`parameters:` `Array` **(optional)**

The parameters objects (see bellow).

```supercollider
groups: [
  (
    name: "Synth",
    parameters: []
  ),
  (
    name: "Envelope",
    parameters: []
  )
]
```

### `parameters:` `Array`

A parameter is a UI representation of a SynthDef argument.

A parameter object can be a simple parameter or a row of parameters.

#### A simple parameter is a Dictionary with keys:

`key:` `Symbol` **(required)**

A SynthDef argument, which represented by the parameter.

`spec:` `ControlSpec or Symbol` **(required or optional with different UI elements)**

A ControlSpec for the parameter.

`name:` `String` **(optional)**

The parameter name. Can be different from the key.

`ui`: `Dictionary` **(required)**

UI element that will control the parameter (see the list of available controllers and their parameters bellow).

```supercollider
(
  key: \amp,
  name: "Amplitude",
  spec: \unipolar,
  ui: (
    type: \knob  
  )
)
```

#### A parameter row is a Dictionary with keys:


