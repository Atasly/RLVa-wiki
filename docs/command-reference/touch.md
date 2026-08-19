# Touch Commands

Commands controlling object interaction and touch behavior.

## @fartouch

```lsl
@fartouch[:max_distance]=<y/n>
```

**Version:** v1.11 (distance parameter added v2.9.20)

Prevents touching objects beyond 1.5m (default). Optional `max_distance` sets custom limit. Multiple objects: retains minimum distance.

### @touchfar

```lsl
@touchfar[:max_distance]=<y/n>
```

**Version:** v2.4 (distance parameter added v2.9.20)

Synonym for `@fartouch`.

## @touchall

```lsl
@touchall=<y/n>
```

**Version:** v2.4

Prevents touching any objects or attachments. Does not apply to HUDs.

## @touchworld

```lsl
@touchworld=<y/n>
```

**Version:** v2.4

Prevents touching objects rezzed in-world (not attachments or HUDs).

### @touchworld

```lsl
@touchworld:<UUID>=<rem/add>
```

**Version:** v2.5

Adds exception to touch a specific object.

## @touchthis

```lsl
@touchthis:<UUID>=<rem/add>
```

**Version:** v2.5

Prevents touching the object with the specified UUID.

## @touchme

```lsl
@touchme=<rem/add>
```

**Version:** v2.6

Adds exception to touch the object containing this script.

## @touchattach

```lsl
@touchattach=<y/n>
```

**Version:** v2.4

Prevents touching attachments (theirs and others'). Does not apply to HUDs.

## @touchattachself

```lsl
@touchattachself=<y/n>
```

**Version:** v2.4

Prevents touching own attachments (but can touch others'). Does not apply to HUDs.

## @touchattachother

```lsl
@touchattachother=<y/n>
```

**Version:** v2.4

Prevents touching others' attachments (but can touch own). Does not apply to HUDs.

### @touchattachother

```lsl
@touchattachother:<UUID>=<y/n>
```

**Version:** v2.9.29

Prevents touching a specific avatar's attachments.

## @touchhud

```lsl
@touchhud[:<UUID>]=<y/n>
```

**Version:** v2.9.20

Prevents touching HUDs. Optional UUID limits to specific HUD.

## @interact

```lsl
@interact=<y/n>
```

**Version:** v2.9.20

Prevents touching any objects, attachments, or HUDs. Also prevents editing, rezzing, and sitting.

---

**See also:** [Clothing & Attachments](clothing-attachments.md) | [Inventory & Shared Folders](inventory-shared.md)
