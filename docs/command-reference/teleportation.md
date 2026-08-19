# Teleportation Commands

Commands controlling teleportation behavior.

## Basic Teleport Restrictions

### @tplocal

```lsl
@tplocal[:max_distance]=<y/n>
```

**Version:** v2.9.20 (RLVa)

!!! warning "EXPERIMENTAL"
    Requires `RLVaExperimentalCommands` to be enabled (Firestorm 7.2.5.81383).

Prevents local teleportation by double-clicking. Optional `max_distance` limits teleport range.

### @tplm

```lsl
@tplm=<y/n>
```

**Version:** v1.0

Prevents using landmarks, picks, or other preset locations to teleport.

### @tploc

```lsl
@tploc=<y/n>
```

**Version:** v1.0

Prevents teleporting to coordinates via the map.

### @tplure

```lsl
@tplure=<y/n>
```

**Version:** v1.0

Auto-discards teleport offers. The offering avatar is notified.

### @tplure_sec

```lsl
@tplure_sec=<y/n>
```

**Version:** v1.21

Secure version — only accepts exceptions from the same object.

### @tplure

```lsl
@tplure:<UUID>=<rem/add>
```

**Version:** v1.0

Adds exception to accept teleport offers from a specific avatar.

---

## Force Teleport

### @tpto (Global)

```lsl
@tpto:<X>/<Y>/<Z>=force
```

**Version:** v1.12

Forces teleport to global coordinates. Inhibited by `@tploc=n` and `@unsit` (v1.15+).

### @tpto (Regional)

```lsl
@tpto:<region_name>/<X_local>/<Y_local>/<Z_local>[;lookat]=force
```

**Version:** v2.9.20

Forces teleport to local coordinates within a specified region.

---

## Auto-Accept

### @accepttp

```lsl
@accepttp[:<UUID>]=<rem/add>
```

**Version:** v1.15 (UUID optional in v1.16)

Auto-accepts teleport offers from the specified avatar (or anyone if UUID omitted in v1.16+).

### @accepttp_sec

```lsl
@accepttp_sec=<y/n>
```

**Version:** v2.9.20

Secure version — only accepts exceptions from the same object.

### @accepttprequest

```lsl
@accepttprequest[:<UUID>]=<rem/add>
```

**Version:** v2.9.20

Auto-accepts teleport requests from the specified avatar (or anyone if UUID omitted).

### @tprequest

```lsl
@tprequest=<y/n>
```

**Version:** v2.9.20

Prevents receiving "user wants to be teleported to your location" requests.

### @tprequest_sec

```lsl
@tprequest_sec=<y/n>
```

**Version:** v2.9.20

Secure version — only accepts exceptions from the same object.

### @tprequest

```lsl
@tprequest:<UUID>=<rem/add>
```

**Version:** v2.9.20

Adds exception to receive teleport requests from a specific avatar.

---

**See also:** [Sitting](sitting.md) | [Location & Names](location-names.md)
