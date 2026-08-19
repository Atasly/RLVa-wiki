# Location & Name Commands

Commands controlling location visibility and name display.

## Location Commands

### @showworldmap

```lsl
@showworldmap=<y/n>
```

**Version:** v1.11

Prevents viewing the world map. Closes if already open.

### @showminimap

```lsl
@showminimap=<y/n>
```

**Version:** v1.11

Prevents viewing the mini map. Closes if already open.

### @showloc

```lsl
@showloc=<y/n>
```

**Version:** v1.12

Prevents knowing current location:

- World map hidden
- Parcel and region name hidden on top menubar
- Cannot create landmarks
- Cannot buy land
- Cannot see location after teleport
- Cannot see location in About box
- System and object messages obfuscated if they contain region/parcel names

!!! note
    `llOwnerSay` calls are NOT obfuscated, so radars still work.

---

## Name Tag Commands

### @shownames

```lsl
@shownames[:except_uuid]=<y/n>
```

**Version:** v1.12.2 (dummy names added v1.16, UUID exception added v2.9.20)

Hides all names (including own) except the specified UUID. Replaces names with dummy names ("Someone", "A resident"), hides tooltips, and disables pie menu profile access.

### @shownames_sec

```lsl
@shownames_sec[:except_uuid]=<y/n>
```

**Version:** v2.9.20

Secure version — only accepts exceptions from the same object.

### @shownametags

```lsl
@shownametags=<y/n>
```

**Version:** v2.9

Like `@shownames` but does not censor chat with dummy names. Hides name tags, radar, and right-click name display.

### @shownametags_sec

```lsl
@shownametags_sec=<y/n>
```

**Version:** v2.9

Secure version — only accepts exceptions from the same object.

### @shownearby

```lsl
@shownearby=<y/n>
```

**Version:** v2.9.29

!!! warning "EXPERIMENTAL"
    Requires `RLVaExperimentalCommands` to be enabled (Firestorm 7.2.5.81383).

Hides names in the "Nearby" tab of the "People" window and censors them in the minimap.

---

## Hovertext Commands

### @showhovertextall

```lsl
@showhovertextall=<y/n>
```

**Version:** v1.19

Prevents reading any hovertext (2D text floating above prims).

### @showhovertext

```lsl
@showhovertext:<UUID>=<y/n>
```

**Version:** v1.19

Prevents reading hovertext on a specific object.

### @showhovertexthud

```lsl
@showhovertexthud=<y/n>
```

**Version:** v1.19

Prevents reading hovertext on HUD objects.

### @showhovertextworld

```lsl
@showhovertextworld=<y/n>
```

**Version:** v1.19

Prevents reading hovertext on in-world objects.

---

**See also:** [Camera & View](camera-view.md) | [Teleportation](teleportation.md)
