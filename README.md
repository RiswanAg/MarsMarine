# Mars Marine

A wave-based survival shooter built in Unreal Engine 5.8. A lone marine holds a
position on the surface of Mars against escalating waves of alien creatures.

## Gameplay

- **Wave survival combat** — aliens spawn in waves that grow harder over time,
  with the ramp capped so later waves stay tough without becoming unwinnable.
- **Ranged combat** — a hitscan assault rifle with muzzle flash, impact, and
  trail VFX driven by Niagara.
- **Mission area boundary** — straying outside the play area triggers a
  warning and a grace-period timer before taking damage, pushing the player
  back toward the fight.
- **Pickups** — health pickups restore the marine between engagements.
- **Game over / restart loop** — death shows a summary (wave reached, kills)
  and automatically restarts into a fresh run.

## Controls

- Move: forward/back and left/right input actions
- Aim: mouse (or gamepad thumbstick, auto-detected)
- Fire: assigned fire-weapon input action

## Tech

- Unreal Engine 5.8, implemented entirely in Blueprints (no C++)
- Enhanced Input for movement, aiming, and firing
- Niagara for weapon and impact effects
- UMG for the player HUD (health, wave, kill count)

## Project layout

- `Content/Blueprints` — gameplay logic: player pawn, alien AI, game mode
  (wave/spawn director), pickups, mission-area volume
- `Content/Characters` — marine and alien character meshes, skeletons, and
  animations
- `Content/Weapons`, `Content/Effects` — weapon assets and particle effects
- `Content/Sounds` — weapon, foley, ambient, UI, and music audio
- `Content/Levels/Mars` — the combat arena
- `Content/UI` — player HUD widget

## Requirements

- Unreal Engine 5.8
