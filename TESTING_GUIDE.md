# Testing Guide for Turtle WoW Compatibility

## Overview
This guide provides instructions for testing the Turtle WoW compatibility changes made to WeakAuras.

## Prerequisites
- Turtle WoW client installed
- WeakAuras addon files copied to `Interface/AddOns/`
- Access to Turtle WoW test server or live server

## Quick Validation Checklist

### 1. Addon Loading
- [ ] Start Turtle WoW client
- [ ] Verify WeakAuras appears in addon list
- [ ] Verify no error messages during login
- [ ] Check addon version shows correctly

### 2. Basic Functionality
- [ ] Open WeakAuras options with `/wa`
- [ ] Create a new aura (simple buff tracker)
- [ ] Apply a buff and verify the aura displays
- [ ] Test aura shows/hides correctly with buff application/removal

### 3. Version Detection
To verify version detection is working correctly, create a custom Lua script:
```lua
/run print("Is Turtle WoW:", WeakAuras.IsTurtleWoW())
/run print("Is Vanilla-like:", WeakAuras.IsVanillaLike())
/run print("Is Classic Era:", WeakAuras.IsClassicEra())
```

Expected output:
- Is Turtle WoW: `true`
- Is Vanilla-like: `true`
- Is Classic Era: `false`

### 4. Feature Availability

#### Features that SHOULD work:
- [x] Buff/debuff tracking
- [x] Cooldown tracking
- [x] Health/power (mana/rage/energy) bars
- [x] Cast bar tracking
- [x] Combat event triggers
- [x] Custom Lua code execution
- [x] Animations
- [x] Sound alerts
- [x] Chat announcements
- [x] Texture displays
- [x] Text displays
- [x] Group/dynamic group displays

#### Features that should be DISABLED (Vanilla API limitations):
- [ ] Focus target (unless Turtle WoW added it)
- [ ] Instance difficulty selection
- [ ] Modern specialization system (Turtle uses talent trees)
- [ ] Arena frames
- [ ] Soft enemy/friend targeting
- [ ] Modern C_Spell API functions

### 5. Encounter Detection

Test in raids:
- [ ] Enter Molten Core
- [ ] Engage a boss (e.g., Lucifron)
- [ ] Verify encounter-based triggers work
- [ ] Test other raid instances if available

### 6. Error Checking

Monitor for errors:
```lua
/console scriptErrors 1
```

Test scenarios that commonly cause errors:
- [ ] Target switching
- [ ] Zone changes
- [ ] Entering/leaving combat
- [ ] Mounting/dismounting
- [ ] Opening/closing talent frame
- [ ] Group invite/leave

### 7. Performance Testing

Check addon performance:
- [ ] Open performance monitor: `/wa profile`
- [ ] Create multiple auras (10-20)
- [ ] Monitor FPS and memory usage
- [ ] Verify no significant performance degradation

## Detailed Test Cases

### Test Case 1: Basic Buff Tracking
1. Create a new aura:
   - Type: Icon
   - Trigger: Aura → Unit Aura
   - Unit: Player
   - Name: "Blessing of Might" (or any buff)
2. Apply the buff
3. Verify icon appears
4. Remove buff
5. Verify icon disappears

### Test Case 2: Cooldown Tracking
1. Create a new aura:
   - Type: Icon
   - Trigger: Status → Cooldown Progress (Spell)
   - Spell: "Fireball" (or any spell)
2. Cast the spell
3. Verify cooldown animation shows
4. Wait for cooldown to complete
5. Verify icon updates correctly

### Test Case 3: Health Tracking
1. Create a new aura:
   - Type: Progress Bar
   - Trigger: Status → Health
   - Unit: Player
2. Take damage
3. Verify bar updates correctly
4. Heal to full
5. Verify bar shows 100%

### Test Case 4: Custom Lua Code
1. Create a new aura with custom trigger:
```lua
function()
  return true, "Test", "Interface\\Icons\\INV_Misc_QuestionMark"
end
```
2. Verify aura displays with custom icon
3. Test that custom actions execute correctly

### Test Case 5: Group/Raid Functionality
1. Join a group or raid
2. Create auras that track group members
3. Verify multi-target tracking works
4. Test dynamic groups with clone per unit

## Known Issues to Watch For

### Potential Issues from Vanilla API Limitations:
1. **Focus Target**: Some auras may try to reference focus, which doesn't exist in Vanilla
2. **Specialization**: Auras checking for specs instead of talent trees
3. **Modern Events**: Auras using events that don't exist in 1.12
4. **Spell IDs**: Some retail spell IDs may not exist in Vanilla

### How to Report Issues:
If you encounter problems:
1. Note the exact error message
2. Capture the steps to reproduce
3. Note which aura or feature caused the issue
4. Check if the issue exists in Vanilla Classic as well
5. Report with `/wa bug` command or via GitHub issues

## Regression Testing

Verify no issues were introduced for other versions:
- Test on Classic Era client (if available)
- Verify Vanilla TOC still works
- Check that version detection doesn't break

## Success Criteria

The implementation is successful if:
- ✅ Addon loads without errors on Turtle WoW
- ✅ Version detection correctly identifies Turtle WoW
- ✅ All Vanilla-compatible features work correctly
- ✅ Modern features are correctly disabled
- ✅ No performance degradation compared to Vanilla
- ✅ Encounter detection works for Vanilla raids
- ✅ No regression in other version support

## Advanced Testing

### Custom Turtle WoW Content
If Turtle WoW has custom content:
1. Visit custom zones
2. Test custom bosses/encounters
3. Add custom encounter IDs to `Types_Turtle.lua` if needed

### API Testing
Test specific API functions:
```lua
-- Test spell info
/run local name, rank, icon = GetSpellInfo(133); print(name, rank, icon)

-- Test talent info  
/run local name, icon, tier, column, rank, maxRank = GetTalentInfo(1, 1); print(name, rank)

-- Test faction info
/run local name, standing = GetFactionInfo(1); print(name, standing)
```

### Event Testing
Monitor which events fire:
```lua
local f = CreateFrame("Frame")
f:RegisterAllEvents()
f:SetScript("OnEvent", function(self, event, ...)
  print("Event:", event)
end)
```

## Cleanup After Testing
- Remove test auras
- Reset WeakAuras settings if needed: `/wa reset`
- Disable script errors: `/console scriptErrors 0`

## Reporting Results

Please report test results including:
- Turtle WoW version/build number
- WeakAuras version tested
- Test cases passed/failed
- Any errors encountered
- Screenshots of any issues
- Performance metrics if relevant

## Contact

For issues specific to Turtle WoW compatibility:
- GitHub: [WeakAurasTurtle repository](https://github.com/Slamrish/WeakAurasTurtle)
- Include "Turtle WoW" in issue title
- Attach error logs and reproduction steps
