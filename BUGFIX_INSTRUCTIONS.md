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
