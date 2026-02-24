# Getting Started

## Installation

### As an Embedded Library

1. Copy the `LibAnimate` folder into your addon's `Libs` directory
2. Add to your addon's `.toc` file:

```
Libs\LibStub\LibStub.lua
Libs\LibAnimate\lib.xml
```

### As a Standalone Addon

1. Place the `LibAnimate` folder in your `Interface/AddOns` directory
2. It will load automatically as a standalone addon

### Dependencies

LibAnimate requires **[LibStub](https://www.curseforge.com/wow/addons/libstub)** for library versioning and management.

## Supported WoW Versions

| Version | Interface Numbers |
|---------|-------------------|
| Retail | 110207, 120001, 120000 |
| TBC Anniversary | 20505 |
| MoP Classic | 50502, 50503 |

## Your First Animation

### 1. Get the Library

```lua
local LibAnimate = LibStub("LibAnimate")
```

### 2. Create a Frame

```lua
local frame = CreateFrame("Frame", nil, UIParent, "BackdropTemplate")
frame:SetSize(100, 100)
frame:SetPoint("CENTER", UIParent, "CENTER", 0, 0)
frame.backdropInfo = {
    bgFile = "Interface\\Buttons\\WHITE8x8",
}
frame:ApplyBackdrop()
frame:SetBackdropColor(0.2, 0.6, 1.0, 1.0)
```

> **Important:** The frame must have exactly **one anchor point** set via `SetPoint()` before animating. Multi-point anchored frames are not supported.

### 3. Play an Entrance Animation

```lua
LibAnimate:Animate(frame, "fadeInUp", {
    duration = 0.8,
    distance = 200,
    onFinished = function(f)
        print("Frame is now visible!")
    end,
})
```

### 4. Play an Attention Seeker

```lua
-- Attention animations return the frame to its original state
LibAnimate:Animate(frame, "heartBeat", {
    duration = 1.3,
})
```

### 5. Play an Exit Animation

```lua
LibAnimate:Animate(frame, "fadeOutDown", {
    duration = 0.6,
    distance = 200,
    onFinished = function(f)
        f:Hide()  -- Hide the frame after exit animation
    end,
})
```

### 6. Stop an Animation

```lua
-- Stops and restores the frame to its pre-animation state
-- Note: onFinished is NOT called when stopping
LibAnimate:Stop(frame)
```

### 7. Check Animation State

```lua
if LibAnimate:IsAnimating(frame) then
    print("Frame is currently animating")
end
```

### 8. Pause and Resume

```lua
-- Pause a queue mid-animation
LibAnimate:PauseQueue(frame)

-- Check if paused
if LibAnimate:IsPaused(frame) then
    print("Animation is paused")
end

-- Resume from where it left off
LibAnimate:ResumeQueue(frame)
```

### 9. Slide Anchor During Animation

```lua
-- Smoothly reposition a frame while its animation continues
LibAnimate:SlideAnchor(frame, 0, 200, 0.3)
```

## Key Concepts

### Animation Types

LibAnimate has three animation types:

| Type | Behavior | Example |
|------|----------|---------|
| **Entrance** | Animates a frame into view | `fadeIn`, `slideInUp`, `zoomIn` |
| **Exit** | Animates a frame out of view (frame left at final state) | `fadeOut`, `slideOutDown`, `zoomOut` |
| **Attention** | Animates in place, returns to original state | `bounce`, `pulse`, `heartBeat` |

### Delay and Repeat

Animations support a `delay` before starting and a `repeatCount` for looping:

```lua
-- Wait 1 second, then pulse 3 times
LibAnimate:Animate(frame, "pulse", {
    delay = 1.0,
    repeatCount = 3,
})

-- Loop infinitely until stopped
LibAnimate:Animate(frame, "heartBeat", { repeatCount = 0 })
-- Later: LibAnimate:Stop(frame)
```

- `delay` only applies before the first play, not between repeats
- `repeatCount = 0` loops infinitely - use `Stop()` to end it
- `onFinished` fires only after the final repeat

### Animation Queues

Chain multiple animations in sequence using `Queue()`:

```lua
LibAnimate:Queue(frame, {
    { name = "fadeInUp", duration = 0.4, distance = 200 },
    {
        name = "pulse",
        delay = 0.5,
        repeatCount = 2,
        onFinished = function(f)
            print("Attention phase done")
        end,
    },
    {
        name = "fadeOutDown",
        delay = 3.0,
        duration = 0.4,
        distance = 200,
        onFinished = function(f)
            f:Hide()
        end,
    },
}, {
    onFinished = function(f)
        print("Entire sequence complete")
    end,
})
```

- Each entry can have its own `duration`, `distance`, `delay`, `repeatCount`, and `onFinished`
- The sequence-level `onFinished` fires after the last step
- Use `ClearQueue(frame)` to cancel everything
- Set `loop = true` in the options to repeat the entire sequence continuously
- Use `PauseQueue()` and `ResumeQueue()` to freeze and resume a queue

### The Distance Parameter

Many animations use `distance` to control how far the frame travels (in pixels). This applies to `translateX` and `translateY` properties in keyframes.

- **Entrance animations:** Frame travels `distance` pixels *from* an offset *to* its anchor point
- **Exit animations:** Frame travels `distance` pixels *away from* its anchor point
- **Attention animations:** Distance controls the magnitude of shake/movement effects

If not specified, the animation's `defaultDistance` is used (typically 300 pixels).

### Anchor Requirements

- Frames **must** have exactly one anchor point set via `SetPoint()`
- LibAnimate stores the anchor on animation start and restores it on `Stop()`
- Use `UpdateAnchor()` to reposition a frame during an active animation

### Pause and Resume

You can freeze an animation or queue mid-progress and resume it later:

```lua
-- Pause on mouse enter, resume on leave
frame:SetScript("OnEnter", function(self)
    LibAnimate:PauseQueue(self)
end)

frame:SetScript("OnLeave", function(self)
    LibAnimate:ResumeQueue(self)
end)

-- Check pause state
if LibAnimate:IsPaused(frame) then
    print("Currently paused")
end
```

- `PauseQueue()` freezes both the animation and any active `SlideAnchor` transition
- `ResumeQueue()` resumes from the exact point where it was paused
- If the frame is not animating or not paused, these are no-ops

### Queue Looping

Set `loop = true` in queue options to restart the sequence from the beginning after the last entry finishes:

```lua
-- Continuous idle animation
LibAnimate:Queue(frame, {
    { name = "pulse", duration = 2.0 },
    { name = "heartBeat", duration = 1.3 },
}, {
    loop = true,
})

-- Stop the loop
LibAnimate:ClearQueue(frame)
```

- The sequence-level `onFinished` is **not** called while looping
- Use `ClearQueue()` or `Stop()` to end a looping queue

### Dynamic Queue Management

You can modify a running queue at runtime by inserting, removing, or skipping entries:

```lua
-- Check current position in the queue
local current, total = LibAnimate:GetQueueInfo(frame)
print("Playing entry " .. current .. " of " .. total)

-- Insert a new step at the end
LibAnimate:InsertQueueEntry(frame, { name = "tada", duration = 0.8 })

-- Insert at a specific position
LibAnimate:InsertQueueEntry(frame, { name = "pulse" }, 2)

-- Remove an entry by index
LibAnimate:RemoveQueueEntry(frame, 3)

-- Skip directly to a specific entry
LibAnimate:SkipToEntry(frame, 2)
```

- `InsertQueueEntry()` validates the animation name and throws if it does not exist
- `RemoveQueueEntry()` adjusts the queue index automatically
- `SkipToEntry()` does not fire `onFinished` callbacks for skipped entries

### Smooth Anchor Sliding

Use `SlideAnchor()` to smoothly reposition a frame's base anchor over a duration without interrupting its animation:

```lua
-- Slide a notification up over 0.3 seconds
LibAnimate:SlideAnchor(notificationFrame, 0, 200, 0.3)
```

- If the frame is not animating, this falls back to `UpdateAnchor()` directly
- If a slide is already in progress, it snaps to completion before the new slide starts
- The slide respects pause state and continues across queue entry transitions

## Next Steps

- **[API Reference](API-Reference)** - Full documentation for all methods
- **[Animation Catalog](Animation-Catalog)** - Browse all 77 built-in animations
- **[Custom Animations](Custom-Animations)** - Create your own animations
- **[Easing Functions](Easing-Functions)** - Control animation timing curves
