# API Reference

All methods are called on the library instance obtained via LibStub:

```lua
local LibAnimate = LibStub("LibAnimate")
```

---

## Animate

```lua
LibAnimate:Animate(frame, animationName, options?) â†’ boolean
```

Plays a registered animation on a frame.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `frame` | `Frame` | âœ… | The WoW frame to animate |
| `animationName` | `string` | âœ… | Name of a registered animation (e.g. `"fadeInUp"`) |
| `options` | `table` | âŒ | Animation options (see below) |

### Options Table

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `duration` | `number` | Animation's `defaultDuration` | Duration in seconds |
| `distance` | `number` | Animation's `defaultDistance` | Travel distance in pixels |
| `onFinished` | `function(frame)` | `nil` | Callback fired when animation completes naturally |

### Returns

`true` if the animation started successfully.

### Behavior

- If the frame is already animating, the current animation is **stopped and restored** before the new one starts.
- **Entrance** animations move the frame from an offset to its current anchor position.
- **Exit** animations move the frame away from its anchor. The frame is left at its final state â€” you should call `frame:Hide()` in `onFinished`.
- **Attention** animations animate in place and automatically return to the original state.
- The `onFinished` callback receives the frame as its argument.

### Errors

- Throws if `frame` is not a valid WoW frame
- Throws if `animationName` is not a registered animation
- Throws if the frame does not have exactly one anchor point

### Example

```lua
LibAnimate:Animate(myFrame, "bounceIn", {
    duration = 0.75,
    distance = 400,
    onFinished = function(frame)
        print(frame:GetName() .. " finished animating!")
    end,
})
```

---

## Stop

```lua
LibAnimate:Stop(frame)
```

Stops any active animation on the frame and **restores** it to its pre-animation state (original anchor position, scale, and alpha).

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `frame` | `Frame` | âœ… | The frame to stop animating |

### Behavior

- The `onFinished` callback is **not** fired when stopping.
- If the frame is not currently animating, this is a no-op.
- The frame's anchor, scale, and alpha are restored to the values captured when `Animate()` was called.

### Example

```lua
-- Stop and let the frame return to where it was
LibAnimate:Stop(myFrame)
```

---

## UpdateAnchor

```lua
LibAnimate:UpdateAnchor(frame, x, y)
```

Updates the base anchor offsets of a frame that is currently animating. Use this when you need to reposition a frame (e.g., a notification moving up in a stack) while its animation continues.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `frame` | `Frame` | âœ… | The frame being animated |
| `x` | `number` | âœ… | New base X offset |
| `y` | `number` | âœ… | New base Y offset |

### Example

```lua
-- Move the notification's base position up while it's fading in
LibAnimate:UpdateAnchor(notificationFrame, 0, 200)
```

---

## IsAnimating

```lua
LibAnimate:IsAnimating(frame) â†’ boolean
```

Checks whether a frame currently has an active animation.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `frame` | `Frame` | âœ… | The frame to check |

### Returns

`true` if the frame is currently being animated by LibAnimate, `false` otherwise.

### Example

```lua
if LibAnimate:IsAnimating(myFrame) then
    LibAnimate:Stop(myFrame)
end
```

---

## GetAnimationInfo

```lua
LibAnimate:GetAnimationInfo(name) â†’ AnimationDefinition | nil
```

Returns the full definition table for a registered animation, or `nil` if no animation with that name exists.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | `string` | âœ… | The animation name to look up |

### Returns

An `AnimationDefinition` table with the following fields:

| Field | Type | Description |
|-------|------|-------------|
| `type` | `string` | `"entrance"`, `"exit"`, or `"attention"` |
| `defaultDuration` | `number?` | Default duration in seconds |
| `defaultDistance` | `number?` | Default distance in pixels |
| `keyframes` | `table[]` | Array of keyframe tables |

### Example

```lua
local info = LibAnimate:GetAnimationInfo("fadeInUp")
if info then
    print("Type:", info.type)
    print("Duration:", info.defaultDuration)
    print("Keyframes:", #info.keyframes)
end
```

---

## GetAnimationNames

```lua
LibAnimate:GetAnimationNames() â†’ string[]
```

Returns an alphabetically sorted list of all registered animation names.

### Returns

A table of strings â€” all animation names currently registered.

### Example

```lua
local names = LibAnimate:GetAnimationNames()
for _, name in ipairs(names) do
    print(name)
end
```

---

## GetEntranceAnimations

```lua
LibAnimate:GetEntranceAnimations() â†’ string[]
```

Returns an alphabetically sorted list of all animations with `type = "entrance"`.

---

## GetExitAnimations

```lua
LibAnimate:GetExitAnimations() â†’ string[]
```

Returns an alphabetically sorted list of all animations with `type = "exit"`.

---

## GetAttentionAnimations

```lua
LibAnimate:GetAttentionAnimations() â†’ string[]
```

Returns an alphabetically sorted list of all animations with `type = "attention"`.

### Example

```lua
-- Print all attention seeker animations
local attention = LibAnimate:GetAttentionAnimations()
for _, name in ipairs(attention) do
    print(name)  -- bounce, flash, headShake, heartBeat, ...
end
```

---

## RegisterAnimation

```lua
LibAnimate:RegisterAnimation(name, definition)
```

Registers a custom animation that can then be played with `Animate()`.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | `string` | âœ… | Unique name for the animation |
| `definition` | `AnimationDefinition` | âœ… | The animation definition table |

### AnimationDefinition Structure

```lua
{
    type = "entrance",          -- "entrance", "exit", or "attention"
    defaultDuration = 0.6,      -- seconds (optional)
    defaultDistance = 300,       -- pixels (optional)
    keyframes = { ... },        -- required, at least 2
}
```

### Keyframe Structure

```lua
{
    progress = 0.0,             -- required: 0.0 to 1.0
    translateX = 0,             -- optional: fraction of distance (default 0)
    translateY = 1.0,           -- optional: fraction of distance (default 0)
    scale = 0.7,                -- optional: uniform scale (default 1.0)
    alpha = 0.5,                -- optional: opacity 0-1 (default 1.0)
    easing = "easeOutCubic",    -- optional: easing for segment STARTING at this keyframe
}
```

### Validation Rules

- `name` must be a non-empty string
- `type` must be `"entrance"`, `"exit"`, or `"attention"`
- Must have at least 2 keyframes
- Keyframes must be sorted by ascending `progress` (0.0 â†’ 1.0)
- Overwrites any existing animation with the same name

### Errors

Throws descriptive error messages on validation failure:
- `"name must be a non-empty string"`
- `"definition must be a table"`
- `"type must be 'entrance', 'exit', or 'attention'"`
- `"keyframes must be a table with at least 2 entries"`
- `"keyframes must be sorted by ascending progress"`

### Example

```lua
LibAnimate:RegisterAnimation("myCustomFade", {
    type = "entrance",
    defaultDuration = 0.5,
    keyframes = {
        { progress = 0.0, alpha = 0, scale = 0.8 },
        { progress = 0.6, alpha = 0.8, scale = 1.05, easing = "easeOutCubic" },
        { progress = 1.0, alpha = 1.0, scale = 1.0, easing = "easeInOutQuad" },
    },
})

-- Now use it like any built-in animation
LibAnimate:Animate(myFrame, "myCustomFade")
```

---

## Type Definitions

### AnimateOpts

```lua
---@class AnimateOpts
---@field duration number?    Duration in seconds
---@field distance number?    Travel distance in pixels
---@field onFinished fun(frame: Frame)?  Completion callback
```

### AnimationDefinition

```lua
---@class AnimationDefinition
---@field type "entrance"|"exit"|"attention"
---@field defaultDuration number?
---@field defaultDistance number?
---@field keyframes Keyframe[]
```

### Keyframe

```lua
---@class Keyframe
---@field progress number       0.0 to 1.0
---@field translateX number?    Fraction of distance (default 0)
---@field translateY number?    Fraction of distance (default 0)
---@field scale number?         Uniform scale (default 1.0, min 0.001)
---@field alpha number?         Opacity (default 1.0)
---@field easing EasingSpec?    Easing for segment starting at this keyframe
```

### EasingSpec

```lua
---@alias EasingSpec string | number[]
-- string: preset name (e.g. "easeOutCubic")
-- number[]: cubic-bezier control points {p1x, p1y, p2x, p2y}
```
