# Easing Functions

Easing functions control the **rate of change** during an animation, making movements feel natural rather than robotic. LibAnimate supports named presets and custom cubic-bezier curves.

## Quick Reference

| Preset | Type | Description |
|--------|------|-------------|
| `linear` | Linear | Constant speed, no acceleration |
| `easeInQuad` | Quadratic | Slow start, accelerating |
| `easeOutQuad` | Quadratic | Fast start, decelerating |
| `easeInOutQuad` | Quadratic | Slow start and end |
| `easeInCubic` | Cubic | Slower start than quad |
| `easeOutCubic` | Cubic | Faster deceleration than quad |
| `easeInOutCubic` | Cubic | Pronounced slow start and end |
| `easeInBack` | Back | Pulls back slightly before moving forward |
| `easeOutBack` | Back | Overshoots then settles |
| `easeInOutBack` | Back | Pulls back, overshoots, then settles |

## How Easing Works

Without easing, animations interpolate linearly - a frame moving 300 pixels over 1 second moves at a constant 300 pixels/second. Easing curves remap the time value to create acceleration and deceleration.

### The Math

Given a time value `t` (0.0 to 1.0), an easing function returns a modified value:

```
linear(0.5)      -> 0.5    (halfway there at halftime)
easeInQuad(0.5)  -> 0.25   (only 25% there at halftime - slow start)
easeOutQuad(0.5) -> 0.75   (already 75% there at halftime - fast start)
```

## Using Easing in Animations

### Per-Segment Easing

Easing is specified on **keyframes** and applies to the segment **starting at that keyframe**:

```lua
keyframes = {
    { progress = 0.0, alpha = 0, easing = "easeOutCubic" },  -- 0 to 0.5: easeOutCubic
    { progress = 0.5, alpha = 0.8, easing = "easeInQuad" },  -- 0.5 to 1.0: easeInQuad
    { progress = 1.0, alpha = 1.0 },                          -- last keyframe's easing is ignored
}
```

### Different Segments, Different Easings

This is powerful for multi-stage animations. For example, an entrance that decelerates smoothly, then a subtle bounce that eases in:

```lua
keyframes = {
    { progress = 0.0, translateY = 1.0, easing = "easeOutCubic" },
    { progress = 0.7, translateY = -0.05, easing = "easeInOutQuad" },
    { progress = 1.0, translateY = 0 },
}
```

### No Easing = Linear

If a keyframe has no `easing` field, that segment uses **linear** interpolation.

## Preset Details

### Linear

```
f(t) = t
```

Constant velocity. Useful for mechanical movements or when combining with other effects.

### Quadratic

```
easeInQuad:    f(t) = t²
easeOutQuad:   f(t) = 1 - (1 - t)²
easeInOutQuad: f(t) = blended ease-in/ease-out
```

Gentle, natural-feeling acceleration. Good default choice for most UI animations.

### Cubic

```
easeInCubic:    f(t) = t³
easeOutCubic:   f(t) = 1 - (1 - t)³
easeInOutCubic: f(t) = blended ease-in/ease-out
```

More pronounced than quadratic. Good for entrances and exits that need to feel snappy.

### Back (Overshoot)

```
easeInBack:    pulls back slightly before advancing
easeOutBack:   overshoots the target then settles back
easeInOutBack: combines both pull-back and overshoot
```

Creates a springy, elastic feel. Uses an overshoot constant of `1.70158` (CSS standard). Great for playful UI elements.

## Custom Cubic-Bezier Curves

For precise control, use a cubic-bezier specification - the same system used by CSS `cubic-bezier()`:

### Inline in Keyframes

Pass a table `{p1x, p1y, p2x, p2y}` as the easing value:

```lua
keyframes = {
    { progress = 0.0, scale = 0, easing = {0.34, 1.56, 0.64, 1.0} },
    { progress = 1.0, scale = 1.0 },
}
```

### The CubicBezier Utility

LibAnimate exposes a `CubicBezier` factory function for creating reusable easing solvers:

```lua
local LibAnimate = LibStub("LibAnimate")

-- Create a solver (same as CSS cubic-bezier(0.25, 0.1, 0.25, 1.0))
local ease = LibAnimate.CubicBezier(0.25, 0.1, 0.25, 1.0)

-- Use it: returns Y value for a given X (time)
local value = ease(0.5)  -- evaluate at t=0.5
```

### How It Works

The solver uses:
1. **Newton-Raphson iteration** (8 iterations) for fast convergence
2. **Binary search fallback** (20 iterations) for edge cases
3. Input clamping to `[0, 1]` for stability

### Common CSS Curves

Here are some popular CSS cubic-bezier curves you can use:

| Name | Control Points | Description |
|------|---------------|-------------|
| CSS `ease` | `{0.25, 0.1, 0.25, 1.0}` | Default CSS transition |
| CSS `ease-in` | `{0.42, 0, 1.0, 1.0}` | Gradual acceleration |
| CSS `ease-out` | `{0, 0, 0.58, 1.0}` | Gradual deceleration |
| CSS `ease-in-out` | `{0.42, 0, 0.58, 1.0}` | Symmetric ease |
| Material Design standard | `{0.4, 0, 0.2, 1.0}` | Google Material motion |
| Material Design decelerate | `{0, 0, 0.2, 1.0}` | Arriving elements |
| Material Design accelerate | `{0.4, 0, 1.0, 1.0}` | Departing elements |
| Spring-like | `{0.34, 1.56, 0.64, 1.0}` | Overshoot and settle |

### Example: Using CSS Curves

```lua
LibAnimate:RegisterAnimation("materialSlideIn", {
    type = "entrance",
    defaultDuration = 0.3,
    defaultDistance = 200,
    keyframes = {
        { progress = 0.0, translateY = 1.0, alpha = 0, easing = {0.0, 0.0, 0.2, 1.0} },
        { progress = 1.0, translateY = 0, alpha = 1.0 },
    },
})
```

## The ApplyEasing Method

LibAnimate also exposes an internal `ApplyEasing` method that evaluates any easing spec at a given time:

```lua
-- With a preset name
local value = LibAnimate:ApplyEasing("easeOutCubic", 0.5)

-- With a cubic-bezier table
local value = LibAnimate:ApplyEasing({0.25, 0.1, 0.25, 1.0}, 0.5)
```

This is primarily used internally but can be useful for debugging or custom interpolation logic.

## Tips

1. **Start with presets** - `easeOutCubic` and `easeOutQuad` are great defaults for entrances
2. **Use `easeInX` for exits** - Acceleration at the start feels natural for departing elements
3. **Back easings for playfulness** - `easeOutBack` gives a satisfying overshoot
4. **Per-segment control** - Different easing per segment lets you craft complex motion profiles
5. **Test with longer durations** - Easing differences are more visible at slower speeds

## See Also

- **[Custom Animations](Custom-Animations)** - Use easing in your own animation definitions
- **[API Reference](API-Reference)** - Full method documentation
- **[Animation Catalog](Animation-Catalog)** - See which built-in animations use which easings