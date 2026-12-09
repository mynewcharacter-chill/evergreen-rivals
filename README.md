# Evergreen Rivals

Roblox Rivals FPS hub.

**Loadstring:**

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/mynewcharacter-chill/evergreen-rivals/main/rivals.lua"))()
```

If a fresh release still looks old, GitHub's raw CDN can serve the previous
copy for a few minutes. Add a cache-buster or load a pinned commit:

```lua
local repo = "mynewcharacter-chill/evergreen-rivals"
local ref = "refs/heads/main"
pcall(function()
    local data = game:GetService("HttpService"):JSONDecode(
        game:HttpGet("https://api.github.com/repos/" .. repo .. "/commits/main"))
    if type(data) == "table" and type(data.sha) == "string" then ref = data.sha end
end)
loadstring(game:HttpGet("https://raw.githubusercontent.com/" .. repo .. "/" .. ref .. "/rivals.lua"))()
```

Open the menu with **Right Ctrl**. Default panic key is **F11**.

## Compatibility (v1.7.6)

- v1.7.6 is the interface rebuild. Every channel is its own menu, reached from
  the left rail (AIM, ESP, ITEMS, SKINS, MOVE, SPOOF, EFFECTS, MISC, UPDATES).
  Each page lays its settings out in left and right cards that grow as the
  gear panels open, so a page is one scroll instead of a 540 px column.
- **SKINS** is the skin changer's own menu now. It has two tabs — **SKINS** and
  **WRAPS** — for the weapon you are holding, and it remembers the last pick per
  weapon in `RivalsSkins.json`. Wraps can be applied with or without a skin.
  Everything happens on your own view-model only: nothing is sent to the server
  and other players never see it. **RE-APPLY** rebuilds the view-model if the
  game replaced it, **CLEAR** goes back to your native skin and wrap.
- **UPDATES** holds the release notes, the one-line loader and a copy button.
- No global `setmetatable` or `__namecall` hooks are installed in any build, so
  the loading-screen `ScriptContext.Error` re-entry / `C stack overflow` loop
  cannot come back.
- v1.7.5 was the first hook-free skin changer: pick a weapon and choose a skin.
- v1.7.4 was a safe-mode build: no global hooks and the skin/AC path disabled.
- v1.7.4 was a safe-mode build: no global hooks and the skin/AC path disabled.
- v1.7.3 removes the loading-screen function hook that caused
  `ScriptContext.Error` re-entry loops and nonstop `C stack overflow` spam.
- v1.7.2 stops the cosmetic, player-data and view-model hooks from stacking on
  every re-exec. That stacking caused growing lag and infinite `Stack overflow`
  spam. The global `__namecall` hook is also disabled in this build.
- v1.7.1 fixes a loader regression that could leave you stuck in third person
  with no weapon view-model and no jump/sprint/slide input. If you still see
  that after updating, rejoin the server once so Rivals' camera and input
  scripts restart.
- Re-executing shuts the previous run down first, so hooks, loops and Drawing
  objects no longer stack up and cause lag or conflicts.
- Hooks and weapon view-model overrides are error-isolated, so a game update
  can't break equip or shooting.
- Fly, noclip, freecam, lighting and particles restore themselves when you
  close the hub or re-execute.
- Dash survives the game consuming its key (`gameProcessedEvent`). Backstab
  primes the melee item modules and only equips from your Backpack when no
  firearm is out, so right-click aim is never stolen.
- The executor name/version prints on load (`[Rivals] executor: ...`) to make
  compatibility reports easier.

## Features

- **AIM** — aimbot, prediction, silent aim, backtrack, magic bullet, trigger
  bot, no recoil, hit marker, kill say.
- **ESP** — boxes, names, distance, health, skeleton, tracers, chams, weapon
  ESP, head dots, off-screen arrows, crosshair.
- **ITEMS** — rapid fire, infinite ammo, no reload, auto sprint, backstab.
- **SKINS** — client-side skins and wraps per weapon, with native restore.
- **UPDATES** — release notes, loader string, license notes.
- **MOVE** — fly, infinite jump, bhop, noclip, dash, spin bot, click TP,
  save/teleport.
- **SPOOF** — anti-aim, server-position evasion, fake lag, hitbox shrink,
  self-invisible, name/AFK spoof, silent walk, fake chat and killfeed.
- **MISC** — notifications, third person, camera FOV, zoom, spectate,
  anti-flashbang, anti camera shake, Legit Mode, HUD list, 3-slot config
  profiles, theme and UI scale.
- **EFFECTS** — snow, rain, lightning, embers, fog, bloom, sun rays, night
  vision, color correction, vignette.

## Notifications

**MISC → Notifications** is the master switch for every hub toast. Inside it:

- **Hit confirm** — `hit <name> -<damage>` when your damage lands (per-target
  cooldown, default 0.75 s).
- **Kill confirm** — `killed <name>` on your kills.
- **Hit cooldown** — how often one target can produce a hit toast.

Turning the master off keeps the hub silent but still prints to the executor
console.

## Evasion

**SPOOF → Evasion** keeps the position replicated to the server away from your
real one, so enemies and raycasts aim at empty space. It hides position; it
does not reduce damage. It pauses for 0.5 s around your own shots and during
backstab, because your hits are validated from the server position too.

## Script source

`rivals.lua` is packed by a two-layer obfuscator: a randomized register VM
with per-build opcodes, derived keys, and call frames; per-string encryption
with mixed transforms; a keyed S-box substitution layer; shuffled base64
alphabets; and integrity checks. The source isn't in this repository.
