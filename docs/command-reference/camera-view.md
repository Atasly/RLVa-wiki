# Camera & View Commands

Commands controlling camera behavior and view restrictions.

!!! info "Source"
    Based on [Camera Commands](https://wiki.catznip.com/index.php?title=Camera_Commands) from the Catznip Wiki and [RLV API Specification](https://wiki.secondlife.com/wiki/LSL_Protocol/RestrainedLoveAPI).

---

## @setcam — Camera Lock

```lsl
@setcam=<n|y>
```

**Version:** RLVa-only

Only one object can hold this lock at a time. When an object holds the lock, all camera commands from all other objects are ignored. When released, all other camera behaviors are restored.

Debug output shows "locked" as the failure message on subsequent attempts.

---

## Camera Positioning (RLVa)

### @setcam_eyeoffset

```lsl
@setcam_eyeoffset[:<vector3>]=force
```

**Version:** RLVa-only

Changes the default camera offset (same effect as changing the `CameraOffsetRearView` debug setting, but without modifying the setting).

**Example:** Move camera further back and slightly up:

```
@setcam_eyeoffset:-2/-0.4/-0.2=force
```

**Restore default:**

```
@setcam_eyeoffset=force
```

---

### @setcam_focus

```lsl
@setcam_focus<agent|object|position>[;<distance>;<direction>]=force
```

**Version:** RLVa

!!! warning "EXPERIMENTAL"
    Requires `RLVaExperimentalCommands` to be enabled (Firestorm 7.2.5.81383).

Moves the camera and focus to the specified position. The user can still change focus afterwards.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| UUID or position | string | UUID of object/agent to focus on, OR a position vector (region coordinates) |
| distance | float | Optional. Camera distance to focus. If omitted, calculated from object size |
| direction | vector | Optional. Normalized directional vector. If omitted, uses current camera |

**Examples:**

Focus on an agent from 20m away:

```
@setcam_focus:<agent_uuid>;20;=force
```

Focus on an object (camera looks along negative X):

```
@setcam_focus:<object_uuid>;;1/0/0=force
```

Focus on a location (camera at <128,128,75> looking down):

```
@setcam_focus:128/128/75;;0/0/1=force
```

---

### @setcam_focusoffset

```lsl
@setcam_focusoffset[:<vector3>]=force
```

**Version:** RLVa-only

Changes the default camera focus offset (same effect as changing the `FocusOffsetRearView` debug setting).

**Example:**

```
@setcam_focusoffset:0.9/-0.7/0.2=force
```

**Restore default:**

```
@setcam_focusoffset=force
```

---

### @setcam_eyeoffsetscale

```lsl
@setcam_eyeoffsetscale=<y/n>
@setcam_eyeoffsetscale=<value>=force
```

**Version:** RLVa-only

Controls the eye offset scale parameter.

---

## Camera Zoom

### @camzoommax

```lsl
@camzoommax:<max_multiplier>=<y/n>
```

**Version:** v2.9

!!! danger "DEPRECATED"
    Deprecated in Firestorm 7.2.5.81383. Use `@setcam_fovmax` instead.

Prevents zooming in beyond `<max_multiplier>` (default: 1.0). Multiple objects: retains smallest value.

### @camzoommin

```lsl
@camzoommin:<min_multiplier>=<y/n>
```

**Version:** v2.9

!!! danger "DEPRECATED"
    Deprecated in Firestorm 7.2.5.81383. Use `@setcam_fovmin` instead.

Prevents zooming out beyond `<min_multiplier>` (default: 1.0). Multiple objects: retains highest value.

### @setcam_fovmin

```lsl
@setcam_fovmin:<angle>=<n|y>
```

**Version:** v2.9.20

Limit the user's FOV angle to a minimum value (angle in radians). Setting `@setcam_fovmin` and `@setcam_fovmax` to the same value locks the FOV.

**Example:** Set minimum FOV to 45°:

```
@setcam_fovmin:0.780=n
```

### @setcam_fovmax

```lsl
@setcam_fovmax:<angle>=<n|y>
```

**Version:** v2.9.20

Limit the user's FOV angle to a maximum value (angle in radians). Setting `@setcam_fovmin` and `@setcam_fovmax` to the same value locks the FOV.

**Example:** Set maximum FOV to 90°:

```
@setcam_fovmax:1.57=n
```

### @setcam_fov

```lsl
@setcam_fov:<angle>=force
```

**Version:** v2.9.20

!!! warning "EXPERIMENTAL"
    Requires `RLVaExperimentalCommands` to be enabled (Firestorm 7.2.5.81383).

Forces the camera to zoom to a specific FOV value (angle in radians). Does not restrict further zooming.

---

## Camera Distance

### @camdistmax

```lsl
@camdistmax:<max_distance>=<y/n>
```

**Version:** v2.9

Prevents moving the camera too far from the avatar. Setting to 0 forces mouselook. Multiple objects: retains smallest value.

### @setcam_avdistmax

```lsl
@setcam_avdistmax:<max_distance>=<y/n>
```

**Version:** v2.9.20

Synonym for `@camdistmax`.

### @camdistmin

```lsl
@camdistmin:<min_distance>=<y/n>
```

**Version:** v2.9

Prevents moving the camera too close to the avatar. Values > 0 force mouselook exit. Multiple objects: retains highest value.

### @setcam_avdistmin

```lsl
@setcam_avdistmin:<min_distance>=<y/n>
```

**Version:** v2.9.20

Synonym for `@camdistmin`.

---

## Visual Effects (RLV)

### @camdrawmin / @camdrawmax

```lsl
@camdrawmin:<min_distance>=<y/n>
@camdrawmax:<max_distance>=<y/n>
```

**Version:** v2.9

Creates concentric spheres with increasing opacity from `@camdrawmin` to `@camdrawmax`.

!!! note
    For better visual effects, consider using `@setsphere` instead — see [Visual Effects (@setsphere)](setsphere-visual-effects.md).

### @camdrawalphamin / @camdrawalphamax

```lsl
@camdrawalphamin:<min_alpha>=<y/n>
@camdrawalphamax:<max_alpha>=<y/n>
```

**Version:** v2.9

Controls opacity range for the visual fog effect.

### @camdrawcolor

```lsl
@camdrawcolor:<red>;<green>;<blue>=<y/n>
```

**Version:** v2.9

Sets the fog color (values 0.0-1.0). Multiple objects: colors are mixed.

---

## Camera Lock

### @camunlock

```lsl
@camunlock=<y/n>
```

**Version:** v2.9

Prevents unlocking the camera from the avatar (no Alt focus or orbit).

### @setcam_unlock

```lsl
@setcam_unlock=<y/n>
```

**Version:** v2.9.20

Synonym for `@camunlock`.

---

## Other Camera Commands

### @setcam_avdist

```lsl
@setcam_avdist:<distance>=<y/n>
```

**Version:** RLVa

Sets the silhouette distance — the distance at which nearby avatars turn into pitch-black silhouettes. This is a modifier that can be stacked (highest value wins).

### @camavdist

```lsl
@camavdist:<distance>=<y/n>
```

**Version:** v2.9

Makes avatars beyond specified distance appear visually muted (pitch black).

### @camtextures

```lsl
@camtextures[:texture_uuid]=<y/n>
```

**Version:** v2.9 (UUID parameter added in v2.9.20)

Ignores all world textures except avatar attachments, skins, and clothes. Materials are untouched. Optional UUID displays that texture everywhere instead of gray.

### @setcam_textures

```lsl
@setcam_textures[:texture_uuid]=<y/n>
```

**Version:** v2.9.20

Synonym for `@camtextures`.

---

## Camera Queries

!!! warning "EXPERIMENTAL"
    All camera query commands require `RLVaExperimentalCommands` to be enabled (Firestorm 7.2.5.81383).

| Command | Version | Description |
|---------|---------|-------------|
| `@getcam_avdistmin=<channel>` | v2.9.20 | Get minimum camera distance |
| `@getcam_avdistmax=<channel>` | v2.9.20 | Get maximum camera distance |
| `@getcam_fovmin=<channel>` | v2.9.20 | Get minimum FOV |
| `@getcam_fovmax=<channel>` | v2.9.20 | Get maximum FOV |
| `@getcam_fov=<channel>` | v2.9.20 | Get current FOV |
| `@getcam_avdist=<channel>` | RLVa | Get current camera-avatar distance |
| `@getcam_textures=<channel>` | RLVa | Get current forced texture UUID |

---

## RLVa-Specific Camera Commands

!!! note "RLVa-specific"
    The following commands are RLVa-specific and not in standard RLV documentation.

### @setcam_mouselook

```lsl
@setcam_mouselook=<y/n>
```

Controls mouselook behavior.

### @setcam_mode

```lsl
@setcam_mode=<y/n>
@setcam_mode=<value>=force
```

**Version:** RLVa

!!! warning "EXPERIMENTAL"
    Requires `RLVaExperimentalCommands` to be enabled (Firestorm 7.2.5.81383).

Controls the camera mode.

### @setcam_origindistmin / @setcam_origindistmax

```lsl
@setcam_origindistmin=<y/n>
@setcam_origindistmax=<y/n>
```

**Version:** RLVa

!!! warning "EXPERIMENTAL"
    Requires `RLVaExperimentalCommands` to be enabled (Firestorm 7.2.5.81383).

Controls the focus distance limits.

---

## Examples

### Change 3rd Person Camera Position

Move camera further back and slightly up (as detailed in [Penny Patton's A Matter of Perspective](http://pennycow.blogspot.be/2011/07/matter-of-perspective.html)):

```
@setcam_eyeoffset:-2/-0.4/-0.2=force
@setcam_focusoffset:0.9/-0.7/0.2=force
```

### Restore Default Camera

```
@setcam_eyeoffset=force
@setcam_focusoffset=force
```

Or if using `@setcam` lock:

```
@setcam=y
```

---

**See also:** [Movement](movement.md) | [Location & Names](location-names.md) | [Visual Effects (@setsphere)](setsphere-visual-effects.md)
