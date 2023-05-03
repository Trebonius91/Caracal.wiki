**andersen_step [number]** _(optional)_

_default: 70_

After how many molecular dynamics time steps the new sampling of the velocities shall take place with the Andersen thermostat ([thermostat](https://github.com/Trebonius91/Caracal/wiki/thermostat)).
Too small values will result in a better temperature conversion but also in a worse ergodicity of the sampling.