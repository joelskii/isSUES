# Critical Bugfix: Defender Double Destruction and Animation Glitch

## Root Cause
The defender placement code uses **PREPEND** (`array{NewDefense} + State.Defenses`) which adds new defenders at index 0, shifting all existing defenders' indices. However, the `PlacedDefenderArrayIndex` stored in placement spots is never updated, causing index mismatches.

### Example of the Bug:
1. King spawned → Index 0
2. Defender 1 placed → Index 0, King shifts to 1, Spot stores "0"
3. Defender 2 placed → Index 0, Defender 1 shifts to 1, King shifts to 2, Spot stores "0"
4. **Both spots have index 0! When one dies, wrong defender gets cleaned up**

## Fix Required

### Location 1: PlaceDefenderAtSpot function (~line 2400)

**FIND:**
```verse
CurrentArrayIndex := State.Defenses.Length
set State.Defenses = array{NewDefense} + State.Defenses
```

**REPLACE WITH:**
```verse
# ✅ FIX: APPEND instead of prepend, and use correct index
CurrentArrayIndex := State.Defenses.Length
set State.Defenses += array{NewDefense}
```

### Location 2: RespawnDefenders function (~line 2670)

**FIND:**
```verse
NewDefense := defense_unit{
    Prop := SpawnedProp, 
    Health := FinalHealth, 
    DefenderTypeIndex := DefenderIdx,
    CurrentVariantLevel := VariantLevel,
    MaybeVariant := false,
    SecondaryProp := RespawnedSecondaryProp  # ✅ NEW
}
CurrentArrayIndex := State.Defenses.Length
set State.Defenses += array{NewDefense}
```

**This one is already correct (uses +=), no change needed**

## Why This Fixes Both Issues

1. **Double Destruction**: Indices now match correctly - each spot points to the right defender
2. **Animation Glitch with King**: King's index no longer shifts when defenders are added, so animation tracking by DefenderIndex works correctly

## Testing
After applying fix:
1. Place 2 defenders
2. Let attackers destroy one defender
3. **ONLY that defender should be destroyed**
4. Let attackers attack king
5. **Animations should play correctly without glitching**

---

# Animation Stacking Bug (Secondary Issue)

## Root Cause
When an attacker finishes killing one defender and moves to the next target (another defender or king), the animation manager is NOT canceled at the START of attacking the new target. It's only canceled when the OLD target dies.

This causes animation routines to stack because:
1. Attacker kills Defender A → animation canceled at END
2. Attacker starts attacking Defender B → NO cancellation at START
3. Old animation context from Defender A still lingers
4. New animation starts for Defender B
5. Both animations try to play → STACKING/GLITCHING

## Fix Required

### Location: AttackSingleDefender function (~line 3050)

**ADD THIS AT THE VERY START OF THE FUNCTION (before navigation):**

```verse
AttackSingleDefender(OwnerAgent:agent, EnemyAgent:agent, EnemyID:int, DefIdx:int, State:player_state, Nav:navigatable, EnemyChar:fort_character, Anim:play_animation_controller)<suspends>:void =
    if (OP := player[OwnerAgent], not OP.IsActive[]): 
        return
    
    # ✅ FIX: CANCEL ANY PREVIOUS ANIMATIONS BEFORE STARTING NEW ATTACK
    if (AnimMgr := AnimationManagers[EnemyAgent]):
        AnimMgr.CancelAllAnimations()
        Print("🔄 [ID:{EnemyID}] CANCELED OLD ANIMATIONS BEFORE ATTACKING DEFENDER {DefIdx}")
    
    # Verify defender still exists
    if (DefIdx < 0 or DefIdx >= State.Defenses.Length):
        return
```

This ensures:
1. **Clean slate**: Old animations are cleared before attacking new target
2. **No stacking**: Only one animation context exists at a time
3. **Smooth transitions**: Attackers don't carry animation baggage between targets

## Testing After Animation Fix
1. Place 2 defenders
2. Let attacker kill Defender A
3. Watch attacker move to Defender B
4. **Animation should play ONCE per attack, not stack/repeat**
5. Let attacker move to king
6. **Animation should play cleanly without glitches**
