# WeakAuras for Turtle WoW

This version of WeakAuras has been adapted for compatibility with Turtle WoW, a Classic+ private server based on Vanilla WoW (1.12).

## What is Turtle WoW?

Turtle WoW is a private Classic+ server that builds upon the foundation of Vanilla WoW (1.12) while introducing new content, custom races, zones, and gameplay features. The server maintains the core Vanilla API while extending it for custom content.

## Installation

1. Download or clone this repository
2. Copy the `WeakAuras`, `WeakAurasOptions`, `WeakAurasModelPaths`, and `WeakAurasTemplates` folders to your Turtle WoW `Interface/AddOns/` directory
3. Restart the game or reload UI
4. The addon will automatically detect Turtle WoW and use the appropriate configuration

## Compatibility

### What Works
- **Core Features**: All core WeakAuras functionality including:
  - Aura/buff/debuff tracking
  - Custom textures and progress bars
  - Cooldown tracking
  - Combat event triggers
  - Custom animations
  - Grouping and positioning
  - Custom code execution
  - Sound and chat announcements

### Turtle WoW Specifics
- **Interface Version**: The addon uses interface version `11200` for Turtle WoW compatibility (standard Vanilla 1.12)
- **API Base**: Built on Vanilla 1.12 API with automatic compatibility layers
- **Encounter Data**: Includes all Vanilla raid bosses (MC, BWL, AQ40, AQ20, ZG, Naxxramas)
  - Custom Turtle WoW encounters can be added to `Types_Turtle.lua` as they become documented

### Known Limitations
The following features are limited due to Vanilla 1.12 API constraints:
- **No Specialization System**: Vanilla WoW uses talent trees, not the modern specialization system
- **Limited C_Spell API**: Uses legacy spell functions (GetSpellInfo, etc.)
- **No Modern UI Features**: Some retail UI features are not available in the Vanilla client
- **Boss Mod Integration**: Limited compared to retail, but compatible with Vanilla-era boss mods

### Potential Issues
- Auras created for retail WoW may not work due to API differences
- Some triggers may need to be adapted for Vanilla spell IDs and mechanics
- Custom Turtle WoW content (races, zones, custom encounters) may require manual configuration

## Development

### Version Detection
The addon uses the `X-Flavor: Turtle` metadata in `WeakAuras_Turtle.toc` to detect Turtle WoW. The version detection functions in `Init.lua` include:
- `WeakAuras.IsTurtleWoW()` - Returns true when running on Turtle WoW
- All combination functions (e.g., `IsClassicOrTBC()`) include Turtle WoW checks

### File Structure
```
WeakAuras/
├── WeakAuras_Turtle.toc     # Turtle WoW TOC file (Interface: 11200)
├── Types_Turtle.lua          # Turtle WoW encounter/zone definitions
├── Init.lua                  # Version detection (includes Turtle support)
└── Compatibility.lua         # API compatibility layers
```

### Adding Turtle WoW Custom Content
To add custom Turtle WoW encounters, edit `WeakAuras/Types_Turtle.lua`:

```lua
local raids = {
  -- ... existing vanilla raids ...
  {
    "Custom Turtle Raid Name",
    {
      { "Boss Name", encounter_id },
      -- Add more bosses
    }
  }
}
```

## Contributing

If you discover Turtle WoW-specific API differences or issues:
1. Document the issue with specific examples
2. Test the behavior on Turtle WoW
3. Submit a pull request with the fix or open an issue

## Support

For Turtle WoW-specific issues:
- Check the [Turtle WoW Wiki](https://turtle-wow.fandom.com/wiki/Addons) for addon compatibility
- Visit the Turtle WoW forums for community support
- Refer to the [Turtle WoW API documentation](https://turtle-wow.fandom.com/wiki/API_Functions) for API details

For general WeakAuras issues:
- See the main [WeakAuras Wiki](https://github.com/WeakAuras/WeakAuras2/wiki)
- Join the [WeakAuras Discord](https://discord.gg/weakauras)

## License

This is a fork of WeakAuras adapted for Turtle WoW compatibility. All credit for the original WeakAuras addon goes to the WeakAuras Team.

## Version History

### v1.0 - Turtle WoW Initial Release
- Created dedicated Turtle WoW TOC file with interface version 11200
- Added Turtle WoW flavor detection
- Created Types_Turtle.lua with Vanilla encounter data
- Updated Init.lua with IsTurtleWoW() helper function
- Full compatibility with Vanilla 1.12 API
