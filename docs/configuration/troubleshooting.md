# Troubleshooting

Common issues and solutions for RLVa.

## RLVa Not Working

### RLVa is Not Responding

**Symptoms:** Commands have no effect, version check returns nothing.

**Solutions:**

1. Ensure RLVa is enabled in Preferences > General
2. Restart the viewer after enabling/disabling
3. Check that the viewer supports RLVa
4. Verify no `@setdebug` restrictions are blocking commands

### Version Check Returns Nothing

**Symptoms:** `/2048 /version` returns no response.

**Solutions:**

1. Wait longer (30-60 seconds after login)
2. Check that the listener is set up correctly
3. Ensure the channel number is non-zero
4. Try a different channel number

## Restrictions Not Working

### Restrictions Not Applying

**Symptoms:** `@detach=n` doesn't lock the object.

**Solutions:**

1. Check the command syntax (no spaces around `=`)
2. Ensure the object is an attachment
3. Verify the object is not nostrip
4. Check for conflicting restrictions

### Restrictions Not Clearing

**Symptoms:** `@detach=y` doesn't unlock the object.

**Solutions:**

1. Use `@clear` to manually clear all restrictions
2. Check if another object has the same restriction
3. Restart the viewer if issues persist

## Shared Folders Not Working

### Cannot List Items

**Symptoms:** `@getinv=2048` returns empty.

**Solutions:**

1. Ensure the `#RLV` folder exists directly under My Inventory
2. Check that items are in sub-folders (not directly in `#RLV`)
3. Verify folder names don't start with `.`

### Cannot Wear Items

**Symptoms:** `@attach:cuffs=force` does nothing.

**Solutions:**

1. Ensure items are in the `#RLV` folder
2. Check that item names contain the attachment point name
3. Verify the folder name is correct
4. Check for `@unsharedwear` restrictions

### Items Not Renaming

**Symptoms:** Items don't get renamed when worn.

**Solutions:**

1. Ensure items are modifiable
2. Check that items are in the `#RLV` folder
3. Verify items don't already contain an attachment point name
4. Try manually renaming the item

## Camera Commands Not Working

### Camera Not Moving

**Symptoms:** `@setcam_focus=force` has no effect.

**Solutions:**

1. Check if `@camunlock=n` is active
2. Ensure the viewer supports the specific camera command
3. Verify the command syntax

### Visual Effects Not Showing

**Symptoms:** `@camtextures=n` doesn't hide textures.

**Solutions:**

1. Check if the viewer supports the command
2. Ensure Basic Shaders are enabled
3. Verify the command syntax

## IM Commands Not Working

### Cannot Send IMs

**Symptoms:** `@sendim=n` doesn't prevent IMs.

**Solutions:**

1. Check the command syntax
2. Verify no exceptions are allowing IMs
3. Check if another object has lifted the restriction

### Cannot Receive IMs

**Symptoms:** `@recvim=n` doesn't block incoming IMs.

**Solutions:**

1. Check the command syntax
2. Verify no exceptions are allowing IMs
3. Check if another object has lifted the restriction

## Performance Issues

### Slow Response

**Symptoms:** Commands take a long time to execute.

**Solutions:**

1. Check network latency
2. Reduce the number of active restrictions
3. Restart the viewer

### Viewer Crashing

**Symptoms:** Viewer crashes when using RLVa commands.

**Solutions:**

1. Update to the latest viewer version
2. Check for conflicting scripts
3. Reduce the number of active RLV objects
4. Report the issue to the viewer developers

## Getting Help

- **Catznip Discord:** [discord.gg/rxKQMG7](https://discord.gg/rxKQMG7)
- **GitHub Issues:** [github.com/KittyBarnett/rlva-docs](https://github.com/KittyBarnett/rlva-docs)
- **Second Life Forums:** Search for "RLVa" or "RLV"

---

**See also:** [Debug Settings](debug-settings.md) | [FAQ](../faq.md)
