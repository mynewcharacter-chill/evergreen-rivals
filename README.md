# Evergreen Rivals

Roblox Rivals FPS hub.

**Loadstring:**

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/mynewcharacter-chill/evergreen-rivals/main/rivals.lua"))()
```

Tactical overlay with aimbot, silent aim, magic bullet, backtrack, ESP, chams,
skin unlocker, backstab, server-position evasion, fly, noclip, spectate, panic
key, 3-slot config profiles, and a theme/UI-scale system.

Open the menu with **Right Ctrl**. Default panic key is **F11**.

## Script source

`rivals.lua` is packed by a two-layer obfuscator: a randomized register VM
with per-build opcodes, derived keys, and call frames; per-string encryption
with mixed transforms; a keyed S-box substitution layer; shuffled base64
alphabets; and integrity checks. The source isn't in this repository.
