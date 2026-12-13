# Evergreen Rivals

Roblox Rivals FPS hub.

**Loadstring:**

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/mynewcharacter-chill/evergreen-rivals/main/rivals.lua"))()
```

This loads a small stub: enter your key, it is verified by the Cloudflare
worker, and only then is the full hub downloaded from Cloudflare and executed.
The hub itself is not on GitHub.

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

## Compatibility (v1.7.84)

- v1.7.84: Aimbot disables Humanoid AutoRotate while locked so body yaw
  sync persists (restored on release); aim-ctrl status in Diagnostics.
- v1.7.83: Aimbot body-facing sync moved to RenderStepped re-apply (can't

- v1.7.83: Aimbot body-facing sync moved to RenderStepped re-apply (can't
  be overwritten); skin requires try plain elevated require first.
- v1.7.82: Aimbot syncs character yaw to aim yaw while locked so shots

- v1.7.82: Aimbot syncs character yaw to aim yaw while locked so shots
  follow the crosshair instead of your previous facing.

- v1.7.81: Skin changer gains unlock-all data layer (ownership checks +
  weapon-data merge, gist-adapted; originals restored on cleanup).

- v1.7.80: Aimbot fallback re-apply is rotation-only (no position snap);
  aim math normalizes stretch-scaled camera basis before angle reads.
- v1.7.79: Camera-freeze fix — aimbot fallback re-apply now expires after

- v1.7.79: Camera-freeze fix — aimbot fallback re-apply now expires after
  60ms and clears when aimbot is off; skin errors shown in sidebar.
- v1.7.78: Slow-executor resilience — skin requires race in spawned

- v1.7.78: Slow-executor resilience — skin requires race in spawned
  threads with deadlines, init can restart, aimbot write-back tolerance
  and RenderStepped re-apply fallback.
- v1.7.77: Aimbot uses KiciaHook's controller write (metatable SetRotation

- v1.7.77: Aimbot uses KiciaHook's controller write (metatable SetRotation
  via coroutine, verified write-back, mouse-move fallback, runs last);
  skin equip destroys old VM first with proto-fetched Destroy/Equip at
  identity 2.
- v1.7.76: Aimbot rotation now uses the KiciaHook write path (metatable SetRotation

- v1.7.76: Aimbot uses KiciaHook's rotation write (metatable SetRotation
  via coroutine.wrap, verified write-back); skin builds use
  _CreateViewModel first with identity-2 Destroy/Equip.
- v1.7.75: Skin engine initializes lazily on first SKINS-tab open (no

- v1.7.75: Skin engine initializes lazily on first SKINS-tab open (no
  forced game-module loads at startup); aimbot controller require retries
  at identity 2.
- v1.7.74: Skin init unblocked — async enum builder, long catalog retry,

- v1.7.74: Skin init unblocked — async enum builder, long catalog retry,
  lazy FighterController re-resolution for weapon detection.
- v1.7.73: Gui skeleton inset leftover removed; skin init requires game

- v1.7.73: Gui skeleton inset leftover removed; skin init requires game
  modules at identity 2 with retries (Solara load failures).
- v1.7.72: Lazy game-module resolution (no synchronous startup requires),

- v1.7.72: Lazy game-module resolution (no synchronous startup requires),
  identity-8 restore after identity-2 attempts, no blocking Enum wait.
- v1.7.71: Solara fixes — module requires retry at identity 2, silent-hook

- v1.7.71: Solara fixes — module requires retry at identity 2, silent-hook
  retry window 5 min, Gui ESP topbar-inset double-count removed.
- v1.7.70: Solara overlays fixed — Drawing force-disabled there (renders

- v1.7.70: Solara overlays fixed — Drawing force-disabled there (renders
  nothing), so ESP/FOV circle/bullet tracers use the Gui path on Solara.
- v1.7.69: Pure-Gui ESP fallback when Drawing is unavailable (Solara),

- v1.7.69: Pure-Gui ESP fallback when Drawing is unavailable (Solara),
  plus multi-identity retry in the skin apply path.
- v1.7.68: Solara overlay hardening — probe-based Drawing resolution,

- v1.7.68: Solara overlay hardening — probe-based Drawing resolution,
  fault-isolated ESP object setup, UPDATES Diagnostics card + self-test.
- v1.7.67: Crash fix — recent additions moved off chunk locals onto

- v1.7.67: Crash fix — recent additions moved off chunk locals onto
  Runtime fields (200-register limit on stricter executors).
- v1.7.66: Silent-aim hook installs lazily with retry (modules re-resolved

- v1.7.66: Silent-aim hook installs lazily with retry (modules re-resolved
  until ready) — fixes slow executors (Solara) where GunModule/UtilityModule
  weren't ready at load.
- v1.7.65: Anti-Katana rebuilt KiciaHook-style — timed deflect detection

- v1.7.65: Anti-Katana rebuilt KiciaHook-style — timed deflect detection
  shapes shots from a side-below origin outside the deflect cone
  (DeflectBlockDot −0.7137) with matched body teleport.
- v1.7.64: Anti-Katana rework — deflect timer read from Inner/item/Data/Get,

- v1.7.64: Anti-Katana rework — deflect timer read from Inner/item/Data/Get,
  katana detection via weapon name incl. Tool fallback, heuristic range
  widened to shooting distance.
- v1.7.63: Stretch guard made relative to the stretch scale and a final

- v1.7.63: Stretch guard made relative to the stretch scale and a final
  RenderPriority.First application point added.
- v1.7.62: Stretch scale matrix re-applied on RenderStepped (with

- v1.7.62: Stretch scale matrix re-applied on RenderStepped (with
  already-scaled guard) so camera-controller overwrites can't cancel it.
- v1.7.61: Stretch Resolution rebuilt with the KiciaHook scale-matrix

- v1.7.61: Stretch Resolution rebuilt with the KiciaHook scale-matrix
  method (true anisotropic stretch, X:Y aspects, no bars/FOV change).
- v1.7.60: Stretch Resolution (MISC) — aspect-based FOV compensation

- v1.7.60: Stretch Resolution (MISC) — aspect-based FOV compensation
  (4:3/16:10/3:2/5:4/16:9), no black bars, composes with Camera FOV/Zoom.
- v1.7.59: Bullet Tracers fixed (Drawing library now resolved properly)

- v1.7.59: Bullet Tracers fixed (Drawing library now resolved properly)
  and customizable — Thickness (1–8) and Color next to Lifetime.
- v1.7.58: Through-wall curve shots apply to every target with aligned

- v1.7.58: Through-wall curve shots apply to every target with aligned
  teleport/encode origins and replication settle waits; Backstab
  Return-after fixed under evasion.
- v1.7.57: Remembered login — the worker logs HWID + key length on login

- v1.7.57: Remembered login — the worker logs HWID + key length on login
  and issues a session; the stub resumes without prompting until it
  expires (master permanent, work.ink 24h). Login log at `/keylog`.
- v1.7.56: Delivery restructured after the v1.7.55 rollback — GitHub hosts

- v1.7.56: Delivery restructured after the v1.7.55 rollback — GitHub hosts
  a small stub that prompts for your key; the Cloudflare worker verifies
  it (master key or work.ink) and only then serves the full hub payload.
- v1.7.54: ESP preview rebuilt from Gui objects inside the preview

- v1.7.54: ESP preview rebuilt from Gui objects inside the preview
  frame — always inside the frame regardless of Drawing offsets.
- v1.7.53: Counter ids derived from HWID — each different PC counts as

- v1.7.53: Counter ids derived from HWID — each different PC counts as
  one user, repeat opens on the same PC count once.
- v1.7.52: User counter ids derived from the account (hashed), so repeat

- v1.7.52: User counter ids derived from the account (hashed), so repeat
  opens count once; owner exclusion removed from the worker.
- v1.7.51: Fixed Reports nav button being covered by the sidebar status

- v1.7.51: Fixed Reports nav button being covered by the sidebar status
  card (compact nav buttons, more list room).
- v1.7.50: Loader card pinned to the top of UPDATES.

- v1.7.50: Loader card pinned to the top of UPDATES.
- v1.7.49: New Reports tab under UPDATES with Bug Report and Feature

- v1.7.49: New Reports tab under UPDATES with Bug Report and Feature
  Suggestion forms (sent to the counter worker, clipboard backup).
- v1.7.48: Anti-Katana fixed — deflect state read from item Inner

- v1.7.48: Anti-Katana fixed — deflect state read from item Inner
  (_deflect_cooldown window vs Info.DeflectCooldown) instead of the
  item wrapper, where the fields never existed.
- v1.7.47: Aimbot Draw FOV restored — toggle in Aimbot settings draws a

- v1.7.47: Aimbot Draw FOV restored — toggle in Aimbot settings draws a
  screen-center circle with radius = FOV value, colored by FOV color.
- v1.7.46: ESP preview box rebuilt from lines (Square anchoring shifted

- v1.7.46: ESP preview box rebuilt from lines (Square anchoring shifted
  it out of the frame in this executor); dummy recentered in a taller
  preview frame and hidden when scrolled out of view.
- v1.7.45: Fixed dragging feature sliders also moving the whole window,

- v1.7.45: Fixed dragging feature sliders also moving the whole window,
  and lowered/compacted the ESP preview dummy so its labels sit inside
  the preview frame.
- v1.7.44: Ragebot and Magic Bullet restored to the previous behavior:

- v1.7.44: Ragebot and Magic Bullet restored to the previous behavior:
  shots fire through the game path and through-wall curve shots teleport
  below the target again (backstab risk accepted per request).
- v1.7.43: Ragebot fires through the game shooting path again (synthetic

- v1.7.43: Ragebot fires through the game shooting path again (synthetic
  input, hook encodes the packet) -- direct-packet ShootEncoded attempts
  spent ammo without registering hits and are dropped. Through-wall
  shots move your body to the validated curve origin first and encode
  from there.
- v1.7.42: Ragebot encoded shots use real EncodeCFrame output from a

- v1.7.42: Ragebot encoded shots use real EncodeCFrame output from a
  validated line-of-sight origin (your body briefly moves to that origin
  near you, never onto the enemy), with gun-cooldown gating -- shots
  validate and land instead of only spending ammo. Synthetic mouse fire
  remains fallback.
- v1.7.41: Ragebot fires with KiciaHook's ShootEncoded method — direct

- v1.7.41: Ragebot fires with KiciaHook's ShootEncoded method — direct
  UseItem packets with sentinel encoded CFrames (look down/up by relative
  height) plus the target part reference; synthetic mouse remains as
  fallback. Shoot-ready gating, shoot frames and On Empty strategy kept.
- v1.7.40: Ragebot follows KiciaHook logic — fires only when the gun's

- v1.7.40: Ragebot follows KiciaHook logic — fires only when the gun's
  shoot cooldown has elapsed, Shoot Frames gating, hacker/health-lead
  target priority, and On Empty weapon strategy (Reload/Swap/
  SwapOrReload by reserve).
- v1.7.39: through-wall curve shots now briefly move you to the

- v1.7.39: through-wall curve shots now briefly move you to the
  line-of-sight origin point near you (never onto the enemy) so encoded
  shots validate from your real position, with a wider origin search.
  ESP bars are lines in preview and in-game.
- v1.7.38: Anti-Backstab defense (detect melee enemies sliding in from

- v1.7.38: Anti-Backstab defense (detect melee enemies sliding in from
  behind, face them, Ragebot prioritizes them) and ESP bars redrawn as
  lines so they sit exactly on the box. Magic Bullet's curve no longer
  teleports your body to the target — shots are encoded from an offset
  origin instead, so you can't be counter-backstabbed at their position.
  Also fixes a dangling Updates bullet that could abort loading.
- v1.7.37: Vape is now the only interface (chooser and MISC switch rows

- v1.7.37: Vape is now the only interface (chooser and MISC switch rows
  removed; saved choices are ignored). Duplicate features removed after a
  full audit: Auto Fire, Rapid Fire, Anti-Aim, Spin Bot, and No Recoil
  camera-freeze (covered by Ragebot/Trigger, Fast Shoot, Server Angle,
  Server Angle Spin, and Rage Recoil respectively). Magic Bullet kept.
  ITEMS regrouped: Auto Sprint and Backstab moved into Rage Utility.
- v1.7.36: Vape interface rebuilt from the VapeV3 source layout —

- v1.7.36: Vape interface rebuilt from the VapeV3 source layout —
  transparent shell, two floating panels (EVERGREEN categories + module
  panel), drag either panel to move, green accent, single-column cards.
  Also fixes a dangling Updates bullet that could abort loading.
- v1.7.35: ESP health/ammo bars aligned for this executor's centered

- v1.7.35: ESP health/ammo bars aligned for this executor's centered
  filled-square drawing (bars floated above their boxes in preview and
  in-game); preview label corrected.
- v1.7.34: fourth interface choice **Vape** — compact floating frame,

- v1.7.34: fourth interface choice **Vape** — compact floating frame,
  slim header, top section tabs, single-column module cards, forced green
  accent, modeled on the real Vape V4 ClickGUI source (400×240 frame,
  40px header, section tabs). Pick it in the chooser or MISC → Interface.
  Also fixes a dangling Updates bullet that could abort loading.
- v1.7.33: interface switching defined early in load so MISC → Interface

- v1.7.33: interface switching defined early in load so MISC → Interface
  rows always work; fallback saves the choice and applies on next execute.
- v1.7.32: third interface choice **Grid** (top channel tabs, wide

- v1.7.32: third interface choice **Grid** (top channel tabs, wide
  two-column cards) alongside Dashboard and ClickGUI — selectable in the
  startup chooser or MISC → Interface. ESP tab gains a live preview pane.
  Scalped from KiciaHook v3: surface aim point with reduction %, trigger
  reaction delay, aimbot activation chance, ESP ammo bar, hacker marking
  in ESP, tracer lifetime, viewmodel offset, no weapon motion, and katana
  manipulate (aim low through deflect).
- v1.7.31: New Flickbot (AIM → Rage) scalped from KiciaHook v3 — aim-key

- v1.7.31: New Flickbot (AIM → Rage) scalped from KiciaHook v3 — aim-key
  press flicks the view to the best target along a curved, humanized
  trajectory (duration/curvature/humanness), optionally fires after the
  shot delay, then cools down. Draw FOV circle removed entirely. ESP
  weapon names now resolve via fighter items and show [DEFLECT] on
  katana-blocking players.
- v1.7.30: targeting skips spawn-protected players (reference

- v1.7.30: targeting skips spawn-protected players (reference
  `Entity.Data.IsInvincible` / InvincibilityParticles detection) across
  aimbot, silent, magic, ragebot and trigger, and nothing fires while the
  hub menu is open or a text box is focused.
- v1.7.29: Ragebot/Auto Fire fire via synthetic mouse input (mouse1click /

- v1.7.29: Ragebot/Auto Fire fire via synthetic mouse input (mouse1click /
  VirtualInputManager at crosshair center, Tool fallback) instead of only
  `Tool:Activate`. In places without a match EnvironmentID, Ragebot engages
  only while the aim key is held; in matches it auto-fires on same-match
  enemies with no key required.
- v1.7.28: Ragebot auto-fires whenever a same-match enemy is in range (no

- v1.7.28: Ragebot auto-fires whenever a same-match enemy is in range (no
  aim key required); the match-end lock-on is prevented by an
  EnvironmentID gate instead. Aimbot targeting gets the same env gate,
  and target-part fallbacks (Head → HitboxHead → HumanoidRootPart).
- v1.7.27: Anti-Katana rebuilt on the reference deflect detection (katana

- v1.7.27: Anti-Katana rebuilt on the reference deflect detection (katana
  attack/deflect cooldown windows + odd deflect hash), applied at targeting
  level across aimbot, silent, magic, ragebot and trigger. Weapons katana
  cannot deflect (Slingshot, Bow, Exogun, Spray, Flamethrower, Grenade
  Launcher, RPG, Crossbow, Daggers) are exempt; name/facing/range heuristic
  remains as fallback.
- v1.7.26: Aimbot now writes through the game's own CameraController

- v1.7.26: Aimbot now writes through the game's own CameraController
  rotation (`SetRotation`) when available — the reference method — instead
  of only poking `cam.CFrame`, which the game's camera step overwrites
  each frame. CFrame fallback moved to very late render priority.
  Targeting falls back Head → HitboxHead → HumanoidRootPart.
- v1.7.25: feature search bar under the page header — type to live-filter

- v1.7.25: feature search bar under the page header — type to live-filter
  every feature/button across all menus; click a result to jump to its
  menu (the row flashes). Clearing the search returns to your menu.
- v1.7.24: Aimbot rebuilt on the reference model — pitch/yaw decomposition

- v1.7.24: Aimbot rebuilt on the reference model — pitch/yaw decomposition
  with Smooth / Linear / Spring / Adaptive smoothing modes (new dropdown
  in AIM settings), lag compensation, deadzone, and sticky target lock.
  Crosshair feature removed.
- v1.7.23: Ragebot rebuilt on the magic-bullet shot path — distance-based

- v1.7.23: Ragebot rebuilt on the magic-bullet shot path — distance-based
  targeting (not screen FOV), 100% hit chance via encoded shots, camera
  snap for rage feel, still gated behind the aim key (hold RMB). New
  **Bullet Tracers** feature (AIM → Rage) draws fading shot lines colored
  by the ESP tracer color; enabled in FULL RAGE.
- v1.7.22: Ragebot and Auto Fire now require the aim key to be held (no

- v1.7.22: Ragebot and Auto Fire now require the aim key to be held (no
  more locking on at match end without input). FULL RAGE no longer enables
  the Aimbot (Magic Bullet covers it). The UPDATES page history is
  consolidated into the newest three release cards plus one summary card.
- v1.7.21: Fast Reload now scales only the resolved reload key's timing

- v1.7.21: Fast Reload now scales only the resolved reload key's timing
  fields (reference method) and retries unscaled if the scaled call errors,
  so reloading at empty can no longer be blocked by the scaling. BROWSE
  reports the weapon count on open and searches ItemLibrary recursively.
- v1.7.20 fixes popup layering: labels inside higher-ZIndex windows (weapon

- v1.7.20 fixes popup layering: labels inside higher-ZIndex windows (weapon
  browser, UI chooser, counter graph, key gate) were rendering behind the
  window background. All hub ScreenGuis now use Sibling ZIndex behavior.
  The weapon browser search starts empty (a stray default text filtered
  out every weapon) and the browser window is draggable by its title bar.
- v1.7.19 fixes the weapon-list nil call (`_skinItemName` was used before

- v1.7.19 fixes the weapon-list nil call (`_skinItemName` was used before
  its declaration) that broke BROWSE. Skin rebuilds now resolve the skin's
  own view-model class (Plex-style) and validate reload/shoot animation
  descriptors against the item info before equipping, fixing empty-mag
  reload errors (`Gun:237 index nil with 'Length'`). FULL RAGE preset now
  also sets backstab to max range (500) with return-after enabled.
- v1.7.18: BROWSE now opens a proper popup weapon browser (searchable,

- v1.7.18: BROWSE now opens a proper popup weapon browser (searchable,
  scrollable, USE EQUIPPED shortcut) instead of an inline panel, with
  load errors and empty lists reported as toasts.
- v1.7.17: backstab and dash now work with Evasion on. Evasion publishes its

- v1.7.17: backstab and dash now work with Evasion on. Evasion publishes its
  last real CFrame; backstab searches from it during the fake-CFrame window
  and only auto-equips a melee (from backpack, even with a gun out) once a
  target is in range. Dash/click-TP start from the real position and move
  evasion's restore point to the landing spot with a 0.25 s pause —
  evasion's fake-position protection is otherwise unchanged. Skin init is
  hardened with guarded requires and per-entry saved-config isolation, and
  the hit-marker sound asset id (a non-audio asset) is fixed.
- v1.7.16 fixes a scoping bug in the skin engine: `COS.ready` was set on a

- v1.7.16 fixes a scoping bug in the skin engine: `COS.ready` was set on a
  nil global after init (console error `attempt to index nil with 'ready'`),
  so the ready flag never became true. Weapon lists now also merge
  ViewModelName candidates and ItemLibrary entries, and BROWSE errors are
  shown as a toast instead of swallowed.
- v1.7.15 fixes skin-built view-models that lacked Animations info (gun

- v1.7.15 fixes skin-built view-models that lacked Animations info (gun
  errored with `index nil with 'Length'` on every reload/shoot). Rebuilt
  VMs are validated for `Info.Animations` before equipping, serial clones
  deep-copy nested tables, a failed primary build falls through to the
  fallback, and the fallback now passes a full cloned serial to the game's
  own `_CreateViewModel` instead of a minimal table (and no longer destroys
  your current view-model before the replacement exists).
- v1.7.14: the skin engine no longer gives up if the cosmetic catalog isn't

- v1.7.14: the skin engine no longer gives up if the cosmetic catalog isn't
  ready at its 4-second check — it retries for up to 12 s. The SKINS page
  works as soon as the engine API exists (not only after the ready flag),
  fighter lookups are error-guarded, and an empty weapon browser now shows
  an explanatory row instead of a blank panel. BROWSE moved next to
  RE-APPLY in the button row.
- v1.7.13 rebuilds aimbot smoothing: a wider response curve (slider 0 is

- v1.7.13 rebuilds aimbot smoothing: a wider response curve (slider 0 is
  snappy, 0.9 is a slow drag, presets retuned to match), lag compensation so
  the crosshair leads strafing targets instead of trailing them, a deadzone
  against micro-jitter, turn-rate caps scaled by responsiveness, a stickier
  0.25 s target lock that drops dead targets immediately, and slow legit
  wander instead of the old high-frequency jitter buzz.
- v1.7.12: SKINS gets a proper **weapon browser** — tap **BROWSE** in Active

- v1.7.12: SKINS gets a proper **weapon browser** — tap **BROWSE** in Active
  loadout, scroll/search every weapon, tap one, and customize it without
  holding it; picks save and apply automatically on equip. **USE EQUIPPED**
  snaps back to your held weapon. **No Reload is removed** (UI, engine and
  presets), and **Auto Swap is out of the FULL RAGE preset** (still available
  manually under ITEMS → Rage Utility).
- v1.7.11 skin fixes: the SKINS/WRAPS tab buttons referenced a `refresh`

- v1.7.11 skin fixes: the SKINS/WRAPS tab buttons referenced a `refresh`
  local declared after them (nil at click time) — now forward-declared;
  weapon detection walks fighter Items with `pairs` again; the view-model
  rebuild no longer requires ReplicatedClass to resolve (falls back to the
  enum-map keys); VM validation accepts a Model-only view-model; module
  resolution falls back to a descendant search; skin matching is
  case-insensitive across catalog item fields. The SKINS status line shows
  live engine diagnostics (`vm=`/`cli=`/`fight=`/`saved=`) and the weapon
  dropdown updates itself on auto-detect.
- v1.7.10 bugfix pass. The aimbot's camera helper built the CFrame facing
  *away* from the target (sign error) — that, not the anti-cheat, was aiming
  you backwards; fixed. Feature rows now respond to clicks on the switch
  itself (the hit area previously excluded the right-hand 90 px), sliders
  accept knob drags, and preset toggle syncing actually registers (it stored
  nil before). Auto-swap now waits for a sustained empty mag and never swaps
  mid-reload or with infinite ammo/no reload on. Backstab can equip a melee
  from your backpack when your hands are free and tells you when no melee is
  in your loadout. Skin picker diagnostics show weapon + option count, and
  catalog/fighter lookups are error-guarded. UI chooser previews are now
  detailed mock windows instead of blank boxes.
- v1.7.9 fixes the long-jump launch (velocity multiplied on every air jump
  press, flinging you out of the map): long jump now applies once per
  airtime with a capped speed, and infinite double jump allows 3 air jumps
  per landing. The aimbot caps per-frame rotation, syncs the server view
  rotation with your camera, and adds legit-mode jitter; FULL RAGE aim
  smoothing is softened to 0.3. No client toggle can bypass a server-side
  anti-cheat — these keep camera motion human-shaped instead.
- Presets now apply fully: FULL RAGE / LEGIT persist the merged settings and
  refresh the hub automatically, so every toggle, slider and dropdown shows
  the preset state. A dedicated **Ragebot** (huge FOV snap + auto-fire) is in
  the AIM Rage card and part of FULL RAGE.
- First run shows an interface chooser: **Dashboard** (wide two-column) or
  **ClickGUI** (narrow Vape-style category panels). The choice is saved per
  device and can be changed anytime in MISC → Interface.
- SKINS works without holding the weapon: pick any weapon from the WEAPON
  list (catalog + your fighter items), choose skin/wrap, and it applies when
  you equip it. Skin buttons show catalog thumbnails and Active loadout has
  a live image preview.
- Keysystem hardened: the saved key record no longer stores the plaintext
  key — it stores a hash plus an HMAC-style signature over HWID+hash+time,
  so editing the file to fake a master key no longer works. Five failed
  attempts lock the gate for 30 s. Existing saved keys are re-entered once.
  The obfuscator already re-randomizes per build (fresh 128-bit seed).
- v1.7.8 is a hotfix for v1.7.7: the added counter/rage locals pushed the
  chunk over the executor Luau 200-local-register limit (`Out of local
  registers when trying to allocate vigFrame`), so the hub failed to load.
  Those blocks are now scoped into their own functions. No feature changes.
- v1.7.7 adds the rage feature set (24 new toggles) plus two built-in presets
  in **MISC → Config**: **FULL RAGE** and **LEGIT**. FULL RAGE enables magic
  aim at 100%, no-spread, fast shoot/reload/equip, instant scope, bullet
  speed, auto-fire, auto-swap on empty, auto heal/ammo pickup, auto-respawn,
  anti-katana, kill aura, boosted movement and server-angle spin. LEGIT is
  aimbot-only with team/visibility checks under Legit Mode caps; every rage
  toggle is off. Presets apply instantly and sync the toggle visuals.
- The aimbot step was rebuilt: it rotates the camera in place instead of
  lerping the whole CFrame (which drifted the camera toward the target and
  snapped), uses delta-time smoothing so it feels identical at any FPS, and
  holds a short target lock instead of re-scanning every frame.
- **SKINS** now has a weapon picker at the top of Active loadout. If
  auto-detect misses your equipped weapon, choose it from the WEAPON list —
  skins and wraps load for that weapon either way.
- A live **users** counter sits at the top-left of the menu. It reports
  distinct players seen in the last 3 minutes; click it for a 24-hour graph
  (15-minute buckets). **UPDATES → Privacy** shows your device id and can
  pause your own presence beats; owner runs are excluded server-side.
- v1.7.6 was the interface rebuild. Every channel is its own menu, reached from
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
  bot, no recoil, hit marker, kill say. Rage: no spread, rage recoil %,
  fast shoot/reload/equip, instant scope, bullet speed, auto fire.
- **ESP** — boxes, names, distance, health, skeleton, tracers, chams, weapon
  ESP, head dots, off-screen arrows, crosshair.
- **ITEMS** — rapid fire, infinite ammo, no reload, auto sprint, backstab.
  Rage utility: auto swap, auto heal, auto ammo, auto respawn, anti katana,
  kill aura.
- **SKINS** — client-side skins and wraps per weapon (manual weapon picker
  works without holding it, catalog thumbnails + preview), native restore.
- **UPDATES** — release notes, loader string, license notes, counter privacy.
- **MOVE** — fly, infinite jump, bhop, noclip, dash, spin bot, click TP,
  save/teleport. Rage movement: walkspeed %, jump power, long jump,
  infinite double jump, speed boost, void while reloading.
- **SPOOF** — anti-aim, server-position evasion, fake lag, hitbox shrink,
  self-invisible, name/AFK spoof, silent walk, fake chat and killfeed.
  Rage: server angle, cheater detector, footsteps.
- **MISC** — notifications, third person, camera FOV, zoom, spectate,
  anti-flashbang, anti camera shake, Legit Mode, HUD list, 3-slot config
  profiles, FULL RAGE and LEGIT presets, FPS unlock, theme and UI scale.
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
