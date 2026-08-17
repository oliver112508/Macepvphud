# PvP Indicators (pvphud)

Fabric client mod: a single draggable HUD bar showing **Stun Slam** and **Breach
Swap** indicators, with configurable text colour, all controlled from a native
in-game settings screen (no ClickGUI).

## Layout

```
com.oliver.pvphud
├── PvpHudClient          entrypoint: registers the HUD layer, detector, keybind
├── config/
│   ├── HudConfig          plain data: enabled, x/y (screen-fraction), colours, timings
│   └── ConfigManager      load/save to config/pvphud.json via Gson
├── detection/
│   ├── IndicatorType       STUN_SLAM / BREACH_SWAP
│   └── CombatDetector      heuristics, wired to AttackEntityCallback
├── hud/
│   └── IndicatorBar        the actual HUD render (HudElement)
└── gui/
    ├── HudConfigScreen     toggle + RGB sliders + "Edit Position" button
    └── HudPositionScreen   drag-to-move screen
```

Drop this into a fresh Fabric mod template, or merge the `com.oliver.pvphud`
package straight into `actiontracker` if you'd rather keep one project — the
HUD/config/GUI code doesn't depend on anything from the detector, so it lifts
cleanly either way.

## Build

Standard Loom workflow:

```
./gradlew build
```

Output jar lands in `build/libs/`. `gradle.properties` is pinned to what you're
already running: MC 1.21.11, Loader 0.18.1, Loom 1.14, Fabric API
0.141.6+1.21.11 — bump the Fabric API number if you're tracking a newer build.

## How the indicators trigger

Both hook off `AttackEntityCallback` (fires client-side the instant you
left-click an entity, before the packet is even sent — the standard,
version-stable Fabric API hook for "player just attacked").

- **Stun Slam**: mace in hand, `player.fallDistance >= 1.5` at the moment of
  the hit (i.e. you fell/jumped into it).
- **Breach Swap**: mace in hand, mace has the Breach enchantment, and you
  switched into that hotbar slot within the last 300ms.

Both thresholds (`STUN_SLAM_MIN_FALL`, `BREACH_SWAP_WINDOW_MS`) are constants
at the top of `CombatDetector` — tune them to taste. If you already have
tighter detection logic in `actiontracker`, the only integration point you
need is calling `IndicatorBar.trigger(IndicatorType.STUN_SLAM)` /
`.trigger(IndicatorType.BREACH_SWAP)` from wherever your existing logic
decides a hit qualifies — everything else (bar, drag, colour, toggle) is
independent of how detection works.

## Things worth double-checking in your IDE before you build

I don't have a live 1.21.11 dev environment to compile against here, and a
few APIs are in flux for this version specifically:

- **`HudElement` / `HudElementRegistry`** (`hud/IndicatorBar.java`,
  `PvpHudClient.java`) — these live under
  `net.fabricmc.fabric.api.client.rendering.v1` as of the 1.21.2 HUD-layer
  rewrite. If your Fabric API build renamed the package, autocomplete will
  find the new one instantly.
- **Breach enchantment lookup** (`CombatDetector.hasBreach`) — data-driven
  enchantments in 1.21+ are accessed through the registry manager rather than
  a static field; the exact accessor names have shifted release to release.
  Wrapped in a try/catch that fails safe (no false trigger) if the shape's
  off, so worst case Breach Swap just doesn't fire until you fix the lookup.
- **Yarn mappings string** in `gradle.properties` — Fabric's blog post on
  1.21.11 mentions Mojang dropped obfuscation, which changes how Yarn/Loom
  version going forward. Worth confirming the exact mapping identifier your
  other projects (`actiontracker`) use and matching it here.

Everything else — config persistence, the drag-to-reposition screen, the RGB
sliders, the fade timing, the toggle button — is plain, version-stable
Minecraft/Fabric code and shouldn't need touching.

## Using it in-game

- Bind **"Open PvP Indicators Menu"** in Controls > Key Binds (unbound by
  default) to pull up the settings screen, or wire `PvpHudClient.openMenu()`
  to a Mod Menu entry / command if you'd rather.
- In the menu: toggle the mod on/off, drag the R/G/B sliders to set the
  indicator text colour, and hit "Edit Position" to drag the bar itself
  anywhere on screen (position is stored as a screen-fraction so it holds up
  across resolution changes).
