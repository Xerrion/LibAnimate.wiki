# API Reference

All methods are called on the library instance obtained via LibStub:

```lua
local LibAnimate = LibStub("LibAnimate")
```

---

## Animate

```lua
LibAnimate:Animate(frame, animationName, options?) → boolean
```

Plays a registered animation on a frame.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `frame` | `Frame` | ✅ | The WoW frame to animate |
| `animationName` | `string` | ✅ | Name of a registered animation (e.g. `"fadeInUp"`) |
| `options` | `table` | ❌ | Animation options (see below) |

### Options Table

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `duration` | `number` | Animation's `defaultDuration` | Duration in seconds |
| `distance` | `number` | Animation's `defaultDistance` | Travel distance in pixels |
| `delay` | `number` | `0` | Delay in seconds before animation starts |
| `repeatCount` | `number` | `1` | Number of times to play (0 = infinite) |
| `onFinished` | `function(frame)` | `nil` | Callback fired when animation completes naturally |

### Returns

`true` if the animation started successfully.

### Behavior

- If the frame is already animating, the current animation is **stopped and restored** before the new one starts.
- **Entrance** animations move the frame from an offset to its current anchor position.
- **Exit** animations move the frame away from its anchor. The frame is left at its final state — you should call `frame:Hide()` in `onFinished`.
- **Attention** animations animate in place and automatically return to the original state.
- If `delay` is set, the frame remains in its pre-animation state for the specified duration before the animation begins.
- If `repeatCount` is greater than 1, the animation replays automatically. Use `0` for infinite looping. The delay only applies before the first play, not between repeats.
- `onFinished` fires only after the final repeat completes.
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

```lua
-- Pulse 3 times with a 0.5s delay before starting
LibAnimate:Animate(myFrame, "pulse", {
    delay = 0.5,
    repeatCount = 3,
    onFinished = function(frame)
        print("Done pulsing!")
    end,
})

-- Loop infinitely until stopped
LibAnimate:Animate(myFrame, "heartBeat", {
    repeatCount = 0,
})
-- Later: LibAnimate:Stop(myFrame)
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
| `frame` | `Frame` | ✅ | The frame to stop animating |

### Behavior

- The `onFinished` callback is **not** fired when stopping.
- If the frame is not currently animating, this is a no-op.
- The frame's anchor, scale, and alpha are restored to the values captured when `Animate()` was called.
- If the frame has an active animation queue, the queue is also cleared.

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
| `frame` | `Frame` | ✅ | The frame being animated |
| `x` | `number` | ✅ | New base X offset |
| `y` | `number` | ✅ | New base Y offset |

### Example

```lua
-- Move the notification's base position up while it's fading in
LibAnimate:UpdateAnchor(notificationFrame, 0, 200)
```

---

## IsAnimating

```lua
LibAnimate:IsAnimating(frame) → boolean
```

Checks whether a frame currently has an active animation.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `frame` | `Frame` | ✅ | The frame to check |

### Returns

`true` if the frame is currently being animated by LibAnimate, `false` otherwise.

### Example

```lua
if LibAnimate:IsAnimating(myFrame) then
    LibAnimate:Stop(myFrame)
end
```

---

## Queue

```lua
LibAnimate:Queue(frame, entries, opts?)
```

Queues a sequence of animations to play one after another on a frame. Each entry can have its own duration, distance, delay, repeatCount, and completion callback.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `frame` | `Frame` | ✅ | The WoW frame to animate |
| `entries` | `QueueEntry[]` | ✅ | Array of animation steps |
| `opts` | `QueueOpts` | ❌ | Sequence-level options |

### QueueEntry Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `name` | `string` | — | Animation name (required) |
| `duration` | `number` | Animation default | Duration override in seconds |
| `distance` | `number` | Animation default | Distance override in pixels |
| `delay` | `number` | `0` | Delay before this step starts |
| `repeatCount` | `number` | `1` | Repeat count (0 = infinite) |
| `onFinished` | `function(frame)` | `nil` | Called when this step completes |

### QueueOpts Fields

| Field | Type | Description |
|-------|------|-------------|
| `onFinished` | `function(frame)` | Called when the entire sequence completes |

### Behavior

- All animation names are validated upfront — an error is thrown immediately if any entry has an invalid name.
- Any existing animation or queue on the frame is stopped before the new queue starts.
- Per-step `onFinished` callbacks fire before the next step begins.
- The sequence-level `onFinished` fires after the last step completes.
- Calling `Animate()` directly on a queued frame clears the queue.
- Calling `Stop()` on a queued frame clears the queue and restores the frame.

### Example: Notification Toast

```lua
LibAnimate:Queue(notificationFrame, {
    {
        name = "fadeInRight",
        duration = 0.3,
        distance = 300,
        onFinished = function(f)
            print("Toast visible!")
        end,
    },
    {
        name = "pulse",
        delay = 0.2,
        repeatCount = 2,
    },
    {
        name = "fadeOutRight",
        delay = 5.0,
        distance = 300,
        onFinished = function(f)
            f:Hide()
        end,
    },
}, {
    onFinished = function(f)
        print("Toast lifecycle complete")
    end,
})
```

---

## ClearQueue

```lua
LibAnimate:ClearQueue(frame)
```

Cancels the animation queue on a frame and stops the current animation. The frame is restored to its pre-animation state. No callbacks are fired.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `frame` | `Frame` | ✅ | The frame to cancel the queue on |

### Example

```lua
LibAnimate:ClearQueue(notificationFrame)
```

---

## IsQueued

```lua
LibAnimate:IsQueued(frame) → boolean
```

Returns whether a frame has an active animation queue.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `frame` | `Frame` | ✅ | The frame to check |

### Returns

`true` if the frame has a pending animation queue, `false` otherwise.

---

## GetAnimationInfo

```lua
LibAnimate:GetAnimationInfo(name) → AnimationDefinition | nil
```

Returns the full definition table for a registered animation, or `nil` if no animation with that name exists.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | `string` | ✅ | The animation name to look up |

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
LibAnimate:GetAnimationNames() → string[]
```

Returns an alphabetically sorted list of all registered animation names.

### Returns

A table of strings — all animation names currently registered.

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
LibAnimate:GetEntranceAnimations() → string[]
```

Returns an alphabetically sorted list of all animations with `type = "entrance"`.

---

## GetExitAnimations

```lua
LibAnimate:GetExitAnimations() → string[]
```

Returns an alphabetically sorted list of all animations with `type = "exit"`.

---

## GetAttentionAnimations

```lua
LibAnimate:GetAttentionAnimations() → string[]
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
| `name` | `string` | ✅ | Unique name for the animation |
| `definition` | `AnimationDefinition` | ✅ | The animation definition table |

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
- Keyframes must be sorted by ascending `progress` (0.0 → 1.0)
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
---@field duration number?       Duration in seconds
---@field distance number?       Distance override in pixels
---@field delay number?          Delay before animation starts
---@field repeatCount number?    Number of times to play (0 = infinite)
---@field onFinished fun(frame: Frame)?  Completion callback
```

### QueueEntry

```lua
---@class QueueEntry
---@field name string            Animation name
---@field duration number?       Duration override in seconds
---@field distance number?       Distance override in pixels
---@field delay number?          Delay before this step starts
---@field repeatCount number?    Repeat count (0 = infinite)
---@field onFinished fun(frame: Frame)?  Step completion callback
```

### QueueOpts

```lua
---@class QueueOpts
---@field onFinished fun(frame: Frame)?  Sequence completion callback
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
