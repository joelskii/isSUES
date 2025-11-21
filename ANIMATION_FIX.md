# Animation Stack Fix for Target Switching

## Problem
When enemies switched from one defender to another, attack animations would stack/overlap, creating visual glitches and performance issues.

## Root Cause
The `animation_manager` class was using `cancelable.Cancel()` but the spawned fiber (`PlayAnimationAsync`) had **no mechanism to respect cancellation**. This meant:

1. When `StartAnimation()` was called every attack interval, it spawned a new fiber
2. The old fiber kept running even after `Cancel()` was called
3. When switching defenders, multiple animation fibers accumulated
4. Each fiber continued playing animations independently, causing stacking

## The Fix

### Before (Broken):
```verse
animation_manager := class:
    var CurrentRoutine : ?cancelable = false
    
    StartAnimation(...):void =
        CancelAllAnimations()
        NewRoutine := spawn{PlayAnimationAsync(...)}
        set CurrentRoutine = option{cancelable[NewRoutine]}
    
    CancelAllAnimations():void =
        if (Routine := CurrentRoutine?):
            Routine.Cancel()  # ❌ This doesn't actually stop the fiber!
    
    PlayAnimationAsync(...)<suspends>:void =
        Anim.PlayAndAwait(Seq)
        Sleep(AttackInterval)
        # ❌ No cancellation handling!
```

### After (Fixed):
```verse
animation_manager := class:
    var CancelEvent : event() = event(){}
    var IsPlaying : logic = false
    
    StartAnimation(...)<suspends>:void =
        CancelAllAnimations()
        Sleep(0.0)  # ✅ Wait a frame for old animation to stop
        
        set IsPlaying = true
        set CancelEvent = event(){}  # ✅ New event for this animation
        
        spawn{PlayAnimationAsync(..., CancelEvent)}
    
    CancelAllAnimations():void =
        if (IsPlaying?):
            CancelEvent.Signal()  # ✅ Signals the fiber to stop
            set IsPlaying = false
    
    PlayAnimationAsync(..., CancelEventToWatch:event())<suspends>:void =
        race:
            block:
                Anim.PlayAndAwait(Seq)
                Sleep(AttackInterval)
            block:
                CancelEventToWatch.Await()  # ✅ Exits when cancelled
```

## Key Changes

1. **Event-Based Cancellation**: Replaced `cancelable` with `event()` for reliable cancellation
2. **Race Block**: Animation fiber now uses `race` to listen for cancellation
3. **Synchronous Wait**: Added `Sleep(0.0)` after cancellation to ensure old fiber exits before starting new one
4. **Per-Animation Events**: Each animation gets its own cancel event, preventing cross-talk

## Why This Works

- When `CancelEvent.Signal()` is called, the race block immediately exits
- The animation fiber terminates cleanly
- `Sleep(0.0)` ensures the old fiber has time to clean up before the new one starts
- New animations can't interfere with each other because each has its own event

## Testing
Test by:
1. Placing multiple defenders
2. Spawning enemies that attack the first defender
3. Killing the first defender
4. Observing enemies switch to the second defender
5. **No animation stacking should occur**

## Additional Notes
- The fix is also applied in `AttackSingleDefender()` where we call `AnimMgr.CancelAllAnimations()` before attacking a new defender
- Changed `StartAnimation()` from `void` to `<suspends>:void` to allow the `Sleep(0.0)` call
- The animation manager is cleaned up when enemies die to prevent memory leaks
