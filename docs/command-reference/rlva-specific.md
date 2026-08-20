# RLVa-Specific Commands

Commands unique to RLVa that are not in the standard RLV documentation.

!!! note "RLVa-specific"
    These commands are specific to RLVa (Kitty Barnett's implementation) and are not available in standard RLV viewers.

!!! info "Icon Legend"
    🧪 Experimental in RLVa — requires `RLVaExperimentalCommands` setting (enabled by default in Firestorm/Alchemy). Standard in RLV (Kokua). · *Version info shown inline after each heading.*

---

## Camera Commands

### @setcam_eyeoffset

```lsl
@setcam_eyeoffset[:<vector3>]=force
```

Changes the default camera offset (same effect as `CameraOffsetRearView` debug setting).

### @setcam_eyeoffsetscale

```lsl
@setcam_eyeoffsetscale=<y/n>
@setcam_eyeoffsetscale=<value>=force
```

Controls the eye offset scale.

### @setcam_focus 🧪

```lsl
@setcam_focus<agent|object|position>[;<distance>;<direction>]=force
```

*Requires `RLVaExperimentalCommands` (Firestorm 7.2.5.81383).*

Moves the camera and focus to the specified position.

| Parameter | Type | Description |
|-----------|------|-------------|
| UUID/position | string | UUID of object/agent or region position vector |
| distance | float | Optional. Camera distance to focus |
| direction | vector | Optional. Normalized directional vector |

### @setcam_focusoffset

```lsl
@setcam_focusoffset[:<vector3>]=force
```

Changes the default camera focus offset (same effect as `FocusOffsetRearView` debug setting).

### @setcam_mode 🧪

```lsl
@setcam_mode=<y/n>
@setcam_mode=<value>=force
```

*Requires `RLVaExperimentalCommands` (Firestorm 7.2.5.81383).*

Controls the camera mode.

### @setcam_mouselook

```lsl
@setcam_mouselook=<y/n>
```

Controls mouselook behavior.

### @setcam_origindistmin / @setcam_origindistmax 🧪

```lsl
@setcam_origindistmin=<y/n>
@setcam_origindistmax=<y/n>
```

*Requires `RLVaExperimentalCommands` (Firestorm 7.2.5.81383).*

Controls the focus distance limits.

---

## Camera Queries 🧪

*All camera query commands require `RLVaExperimentalCommands` (Firestorm 7.2.5.81383).*

### @getcam_avdist

```lsl
@getcam_avdist=<channel_number>
```

Returns the current camera-avatar distance.

### @getcam_avdistmax / @getcam_avdistmin

```lsl
@getcam_avdistmax=<channel_number>
@getcam_avdistmin=<channel_number>
```

Returns the maximum/minimum camera-avatar distance.

### @getcam_fov

```lsl
@getcam_fov=<channel_number>
```

Returns the current field of view.

### @getcam_fovmax / @getcam_fovmin

```lsl
@getcam_fovmax=<channel_number>
@getcam_fovmin=<channel_number>
```

Returns the maximum/minimum FOV.

### @getcam_textures

```lsl
@getcam_textures=<channel_number>
```

Returns the current forced texture UUID.

---

## Movement Commands

### @jump

```lsl
@jump=<y/n>
```

Controls whether the avatar can jump.

---

## Overlay Commands

### @setoverlay

```lsl
@setoverlay=<add/rem>
```

Activates/deactivates the overlay layer.

### @setoverlay_alpha

```lsl
@setoverlay_alpha=<value>=force
```

Sets the overlay alpha (transparency).

### @setoverlay_texture

```lsl
@setoverlay_texture=<uuid>=force
```

Sets the overlay texture.

### @setoverlay_tint

```lsl
@setoverlay_tint=<r>;<g>;<b>=force
```

Sets the overlay tint color.

### @setoverlay_touch

```lsl
@setoverlay_touch=<value>=force
```

Controls overlay touch behavior.

### @setoverlay_tween

```lsl
@setoverlay_tween=<y/n>
@setoverlay_tween=<value>=force
```

Controls overlay tweening.

---

## Sphere Commands

!!! info "Detailed Documentation"
    For complete documentation with examples and images, see [Visual Effects (@setsphere)](setsphere-visual-effects.md).

### @setsphere

```lsl
@setsphere=<add/rem>
```

Activates/deactivates the sphere effect.

### @setsphere_mode

```lsl
@setsphere_mode=<value>=force
```

| Value | Mode |
|-------|------|
| 0 | Blend (default) |
| 1 | Blur (Fixed) |
| 2 | Blur (2) |
| 3 | Chromatic Aberration |
| 4 | Pixelate |

### @setsphere_origin

```lsl
@setsphere_origin=<value>=force
```

| Value | Origin |
|-------|--------|
| 0 | Avatar (default) |
| 1 | Camera |

### @setsphere_distmin / @setsphere_distmax

```lsl
@setsphere_distmin=<value>=force
@setsphere_distmax=<value>=force
```

Sets the distance limits (in meters).

### @setsphere_distextend

```lsl
@setsphere_distextend=<value>=force
```

| Value | Description |
|-------|-------------|
| 0 | Effect only within min/max |
| 1 | Extend outward (default) |
| 2 | Extend inward |
| 3 | Extend both |

### @setsphere_param

```lsl
@setsphere_param=<value>=force
```

Mode-specific parameter vector (see [Visual Effects](setsphere-visual-effects.md)).

### @setsphere_valuemin / @setsphere_valuemax

```lsl
@setsphere_valuemin=<value>=force
@setsphere_valuemax=<value>=force
```

Sets the effect strength at min/max distance (0.0-1.0).

### @setsphere_color

```lsl
@setsphere_color=<r>;<g>;<b>=force
```

Sets the sphere color (blend mode).

### @setsphere_tween

```lsl
@setsphere_tween=<value>=force
```

When non-zero, modifier changes transition smoothly over the specified duration (seconds).

---

## View Commands

### @viewtransparent 🧪

```lsl
@viewtransparent=<y/n>
```

*Requires `RLVaExperimentalCommands` (Firestorm 7.2.5.81383).*

Controls transparent rendering mode.

### @viewwireframe 🧪

```lsl
@viewwireframe=<y/n>
```

*Requires `RLVaExperimentalCommands` (Firestorm 7.2.5.81383).*

Controls wireframe rendering mode.

### @showself 🧪

```lsl
@showself=<y/n>
```

*Requires `RLVaExperimentalCommands` (Firestorm 7.2.5.81383).*

Controls whether the avatar's own name tag is shown.

### @showselfhead 🧪

```lsl
@showselfhead=<y/n>
```

*Requires `RLVaExperimentalCommands` (Firestorm 7.2.5.81383).*

Controls whether the avatar's own head is shown.

---

## Inventory Commands

### @getattachnames 🧪

```lsl
@getattachnames=<channel_number>
```

*Requires `RLVaExperimentalCommands` (Firestorm 7.2.5.81383).*

Returns attachment point names.

### @getoutfitnames 🧪

```lsl
@getoutfitnames=<channel_number>
```

*Requires `RLVaExperimentalCommands` (Firestorm 7.2.5.81383).*

Returns clothing layer names.

### @getaddattachnames / @getremattachnames 🧪

```lsl
@getaddattachnames=<channel_number>
@getremattachnames=<channel_number>
```

*Requires `RLVaExperimentalCommands` (Firestorm 7.2.5.81383).*

Returns names for add/remove attachment restrictions.

### @getaddoutfitnames / @getremoutfitnames 🧪

```lsl
@getaddoutfitnames=<channel_number>
@getremoutfitnames=<channel_number>
```

*Requires `RLVaExperimentalCommands` (Firestorm 7.2.5.81383).*

Returns names for add/remove outfit restrictions.

---

## Other Commands

### @getcommand

```lsl
@getcommand=<channel_number>
```

Returns a list of all commands supported by the viewer.

### @getheightoffset

```lsl
@getheightoffset=<channel_number>
```

Returns the current height offset value.

### @buy

```lsl
@buy=<y/n>
```

Controls whether the avatar can buy items.

### @pay

```lsl
@pay=<y/n>
```

Controls whether the avatar can pay objects/avatars.

---

**See also:** [Camera & View](camera-view.md) | [Viewer Control](viewer-control.md) | [Visual Effects (@setsphere)](setsphere-visual-effects.md)
