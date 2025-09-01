# SpellLib Documentation

SpellLib is an extension library for SpellCore that provides utility functions for model manipulation, particle effects, and vanilla model hiding to enhance spell visual effects.

---

## Initial setup

To use SpellLib in your avatar:

1. Ensure you have **SpellCore** installed in your avatar folder
2. Place **SpellLib.lua** in your avatar folder
3. Require the library in your script:

```lua
local spellib = require('SpellLib')
```

---

## Core Functions

### Model Visibility Control

#### `hide_vanilla_model(...)`
Hides the vanilla Minecraft model for arrows and tridents belonging to specified spells.

**Parameters:**
- `...` - Spell names (strings) whose vanilla models should be hidden

**Example:**
```lua
spellib.hide_vanilla_model("Fireball", "Ice Spike")
```

#### `show_vanilla_model(...)`
Shows the vanilla Minecraft model for arrows and tridents belonging to specified spells.

**Parameters:**
- `...` - Spell names (strings) whose vanilla models should be shown

**Example:**
```lua
spellib.show_vanilla_model("Fireball")
```

---

### Model Transformation Utilities

#### `summon(model, pos, rot, scale)`
Creates a copy of a model in the world with specified transformation.

**Parameters:**
- `model` - The model to copy
- `pos` - Position vector (default: player position)
- `rot` - Rotation vector (default: vec(0,0,0))
- `scale` - Scale vector (default: vec(1,1,1))

**Returns:** The copied model object

**Example:**
```lua
local fireball = spellib.summon(models.fireball, player:getPos(), vec(0, 90, 0), vec(2, 2, 2))
```

#### `move(model, offset, time, delta)`
Moves a model smoothly over time.

**Parameters:**
- `model` - Model to move
- `offset` - Movement offset vector
- `time` - Duration in ticks
- `delta` - Optional delta time

**Returns:** The model object

**Example:**
```lua
spellib.move(fireball, vec(0, 5, 0), 20) -- Move up 5 blocks over 1 second
```

#### `scale(model, offset, time, delta)`
Scales a model smoothly over time.

**Parameters:**
- `model` - Model to scale
- `offset` - Scale offset vector
- `time` - Duration in ticks
- `delta` - Optional delta time

**Returns:** The model object

**Example:**
```lua
spellib.scale(fireball, vec(1, 1, 1), 10) -- Double size over 0.5 seconds
```

#### `rotate(model, offset, time, delta)`
Rotates a model smoothly over time.

**Parameters:**
- `model` - Model to rotate
- `offset` - Rotation offset vector
- `time` - Duration in ticks
- `delta` - Optional delta time

**Returns:** The model object

**Example:**
```lua
spellib.rotate(fireball, vec(0, 180, 0), 20) -- Rotate 180 degrees over 1 second
```

---

### Projectile Utilities

#### `follow(projectile, model, delta, follow)`
Makes a model follow a projectile's position and rotation. **Must be called continuously** (in tick or render events).

**Parameters:**
- `projectile` - The projectile to follow
- `model` - Model to position
- `delta` - Delta time from render event (number from 0 to 1 indicating time between ticks)
- `follow` - Optional table with `pos` and `rot` multipliers. Set vector components to 0 to ignore following on that axis.

**Example:**
```lua
function mySpell:render(delta)
    -- Follow only on X and Z axes, ignore Y axis rotation
    spellib.follow(self, models.mySpellModel, delta, {
        pos = vec(1, 1, 1), 
        rot = vec(1, 0, 1) -- Ignore Y rotation
    })
end
```

#### `trailEffect(func, projectile, distance, delta, axis)`
Executes a function at regular intervals along a projectile's path. **Must be called continuously** (in tick or render events).

**Parameters:**
- `func` - Function to execute (receives projectile, position, delta)
- `projectile` - The projectile to track
- `distance` - Interval distance
- `delta` - Delta time from render event (number from 0 to 1 indicating time between ticks)
- `axis` - Optional axis filter vector

**Example:**
```lua
function mySpell:render(delta)
    spellib.trailEffect(
        function(proj, pos)
            particles:newParticle("flame", pos)
        end,
        self, 0.5, delta
    )
end
```

---

### Particle Effects

#### `puff(particleID, pos, count, maxSpeed, color, lifetime, gravity)`
Creates a burst of particles with randomized velocities.

**Parameters:**
- `particleID` - Particle type ID (default: "dust 1 1 1 1")
- `pos` - Position vector
- `count` - Number of particles (default: 20)
- `maxSpeed` - Maximum particle speed (default: 0.1)
- `color` - Optional particle color
- `lifetime` - Particle lifetime (default: 20)
- `gravity` - Particle gravity (default: 0.3)

**Example:**
```lua
spellib.puff("flame", hitPos, 30, 0.2, nil, 30, 0.1)
```

---

### Potion Utilities

#### `getPotionEffects(potion_entity, unified)`
Returns all effects from a potion entity.

**Parameters:**
- `potion_entity` - The potion entity
- `unified` - If true, removes "long_" and "strong_" prefixes

**Returns:** Table of potion effects

#### `getPotionEffect(potion_entity, unified)`
Returns the primary effect from a potion entity.

**Parameters:**
- `potion_entity` - The potion entity
- `unified` - If true, removes "long_" and "strong_" prefixes

**Returns:** Potion effect ID string

---

## Usage Examples

### Creating an Animated Fireball Spell

```lua
local spellcore = require('SpellCore')
local spellib = require('SpellLib')

-- Create fireball spell
local fireball = spellcore.newSpell("Fireball", 'entity:getType() == "minecraft:arrow"')

-- Hide vanilla arrow model
spellib.hide_vanilla_model("Fireball")

function fireball:init()
    -- Create fireball model when arrow is shot
    self.fireballModel = spellib.summon(models.fireball, self:getPos(), nil, vec(0.5, 0.5, 0.5))
    spellib.scale(self.fireballModel, vec(0.5, 0.5, 0.5), 5) -- Grow animation
end

function fireball:render(delta)
    -- Make model follow arrow (called every frame)
    spellib.follow(self, self.fireballModel, delta, {pos = vec(1, 1, 1)})
    
    -- Add trail particles (called every frame)
    spellib.trailEffect(
        function(proj, pos)
            spellib.puff("flame", pos, 3, 0.05)
        end,
        self, 0.3, delta
    )
end

function fireball:stuck()
	if self:isJustStuck() then
    	-- Explosion effect on impact
    	spellib.puff("explosion", self:getLastPos(), 50, 0.3, nil, 40, 0.1)
    	self.fireballModel:remove() -- Remove model
	end
end
```

### Creating a Rotating Shield Spell

```lua
local shield = spellcore.newSpell("Shield", 'entity:getType() == "minecraft:trident"')

function shield:init()
    self.shieldModel = spellib.summon(models.shield, self:getPos())
    spellib.rotate(self.shieldModel, vec(0, 360, 0), 40) -- Continuous rotation
end

function shield:render(delta)
    -- Update shield position every frame
    spellib.follow(self, self.shieldModel, delta)
end
```

---

## Notes

- Transformation functions (`move`, `scale`, `rotate`) use world time for animation
- All position parameters use Minecraft coordinates (multiplied by 16 internally for model positioning)
- The library automatically manages transformation cleanup
- Vanilla model hiding only works for arrows and tridents
- `follow()` and `trailEffect()` must be called continuously in tick or render events

For more information about SpellCore functionality, refer to the [SpellCore wiki](https://github.com/l-Rocka-l/SpellCore/wiki).