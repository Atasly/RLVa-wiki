# Movement Commands

Commands controlling avatar movement.

## @fly

```lsl
@fly=<y/n>
```

**Version:** v1.12.2

Prevents the user from flying.

## @temprun

```lsl
@temprun=<y/n>
```

**Version:** v2.7

Prevents running by double-tapping an arrow key. Use with `@alwaysrun` to completely prevent running.

## @alwaysrun

```lsl
@alwaysrun=<y/n>
```

**Version:** v2.7

Prevents switching to run mode via Ctrl-R. Use with `@temprun` to completely prevent running.

## @setrot

```lsl
@setrot:<angle_in_radians>=force
```

**Version:** v1.17

Forces the avatar to rotate towards a direction specified by an angle in radians from north.

!!! note
    Not very precise. Best to check with `llGetRot()` first, or make the avatar turn twice (first 180+desired angle, then the angle needed).

## @adjustheight

```lsl
@adjustheight:<distance>;<factor>[;delta_in_meters]=force
```

**Version:** v2.5

Forces the avatar to modify its Z-offset (altitude). The `distance` is the pelvis-to-foot distance in meters.

!!! note
    Some viewers do not implement this command.

## @jump

!!! note "RLVa-specific"
    This command is RLVa-specific and not in the standard RLV documentation.

```lsl
@jump=<y/n>
```

Controls whether the avatar can jump.

---

**See also:** [Camera & View](camera-view.md) | [Sitting](sitting.md)
