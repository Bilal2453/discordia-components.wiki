To have this extension enabled at all, you will have to require it. When you do so some returns are provided, they are not mandator but may help you. Where main entry point is `discordia `module itself, with the builder [[Components]].

```lua
local discordia = require("discordia")
local Components = discordia.Components
```
vs
```lua
local discordia_components = require("discordia-components")
local Components = discordia_components.Components
```

## The Fields
Those fields are both patched into `discordia`'s init and returned by this module.

| Field | Type |
|-|-|
| Components | [[Components]] |
| Button | [[Button]] |
| SelectMenu | [[SelectMenu]] |
| SelectMenu | [[SelectMenu]] |
