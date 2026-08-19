# Chat & Instant Message Commands

Commands controlling chat, emotes, and instant messages.

## Chat Commands

### @sendchat

```lsl
@sendchat=<y/n>
```

**Version:** v1.0b

Prevents typing on channel 0. Emotes and `/` messages go through but are truncated (30 chars for emotes, 15 for `/` messages). Special signs and content after `.` are discarded.

### @chatshout

```lsl
@chatshout=<y/n>
```

**Version:** v1.15

Forces normal chat even when user tries to shout.

### @chatnormal

```lsl
@chatnormal=<y/n>
```

**Version:** v1.15

Forces whisper even when user tries to shout or chat normally.

### @chatwhisper

```lsl
@chatwhisper=<y/n>
```

**Version:** v1.15

Forces normal chat even when user tries to whisper.

### @redirchat

```lsl
@redirchat:<channel_number>=<rem/add>
```

**Version:** v1.16

Redirects public channel (`/0`) messages to a private channel. Does not apply to emotes.

!!! note
    As of RLV v1.22.1 / RLVa 1.1.0, `@redirchat` truncated emotes on channel 0. An additional `@emote=add` works around this. Fixed in v1.24 / v2.0.

### @recvchat

```lsl
@recvchat=<y/n>
```

**Version:** v1.0b

Prevents hearing public chat (emotes still visible).

### @recvchat_sec

```lsl
@recvchat_sec=<y/n>
```

**Version:** v1.21

Secure version — only accepts exceptions from the same object.

### @recvchat

```lsl
@recvchat:<UUID>=<rem/add>
```

**Version:** v1.01

Adds exception to hear chat from a specific avatar.

### @recvchatfrom

```lsl
@recvchatfrom:<UUID>=<y/n>
```

**Version:** v2.3 / v1.25

Prevents hearing chat from a specific avatar.

### @sendgesture

```lsl
@sendgesture=<y/n>
```

**Version:** v2.9.20

!!! warning "EXPERIMENTAL"
    Requires `RLVaExperimentalCommands` to be enabled (Firestorm 7.2.5.81383).

Prevents sending gestures (chat, animation, sound).

---

## Emote Commands

### @emote

```lsl
@emote=<rem/add>
```

**Version:** v1.01

Adds exception to prevent emote truncation.

### @rediremote

```lsl
@rediremote:<channel_number>=<rem/add>
```

**Version:** v1.19

Redirects emotes on public channel to a private channel.

### @recvemote

```lsl
@recvemote=<y/n>
```

**Version:** v1.19

Prevents seeing emotes in public chat.

### @recvemotefrom

```lsl
@recvemotefrom:<UUID>=<y/n>
```

**Version:** v2.4

Prevents seeing emotes from a specific avatar.

### @recvemote_sec

```lsl
@recvemote_sec=<y/n>
```

**Version:** v1.21

Secure version — only accepts exceptions from the same object.

### @recvemote

```lsl
@recvemote:<UUID>=<rem/add>
```

**Version:** v1.19

Adds exception to see emotes from a specific avatar.

---

## Private Channel Commands

### @sendchannel

```lsl
@sendchannel[:<channel>]=<y/n>
```

**Version:** v1.10

Prevents sending on private channels. Specifying a channel creates an exception.

### @sendchannel_sec

```lsl
@sendchannel_sec[:<channel>]=<y/n>
```

**Version:** v1.10

Secure version — only accepts exceptions from the same object.

### @sendchannel_except

```lsl
@sendchannel_except:<channel>=<y/n>
```

**Version:** v2.9.20

!!! warning "EXPERIMENTAL"
    Requires `RLVaExperimentalCommands` to be enabled (Firestorm 7.2.5.81383).

Prevents sending messages on the specified channel.

### @sendchannel_except_sec

```lsl
@sendchannel_except_sec:<channel>=<y/n>
```

**Version:** v2.9.20

!!! warning "EXPERIMENTAL"
    Requires `RLVaExperimentalCommands` to be enabled (Firestorm 7.2.5.81383).

Secure version — only accepts exceptions from the same object.

---

## Instant Message Commands

### @sendim

```lsl
@sendim=<y/n>
```

**Version:** v1.0b

Prevents sending IMs. A bogus message is sent to the receiver.

### @sendim_sec

```lsl
@sendim_sec=<y/n>
```

**Version:** v1.21

Secure version — only accepts exceptions from the same object.

### @sendim

```lsl
@sendim:<UUID_or_group_name>=<rem/add>
```

**Version:** v1.01 (group support added v2.9.29)

Adds exception to send IMs to a specific avatar or group. Use `"allgroups"` for all groups.

### @sendimto

```lsl
@sendimto:<UUID_or_group_name>=<y/n>
```

**Version:** v2.3 / v1.25 (group support added v2.9.29)

Prevents sending IMs to a specific avatar or group.

### @startim

```lsl
@startim=<y/n>
```

**Version:** v2.6

Prevents starting new IM sessions. Existing sessions are unaffected.

### @startim

```lsl
@startim:<UUID>=<rem/add>
```

**Version:** v2.6

Adds exception to start IM session with a specific avatar.

### @startimto

```lsl
@startimto:<UUID>=<y/n>
```

**Version:** v2.6

Prevents starting IM session with a specific avatar.

### @recvim

```lsl
@recvim=<y/n>
```

**Version:** v1.0b

Prevents receiving IMs. Sender is notified.

### @recvim_sec

```lsl
@recvim_sec=<y/n>
```

**Version:** v1.21

Secure version — only accepts exceptions from the same object.

### @recvim

```lsl
@recvim:<UUID_or_group_name>=<rem/add>
```

**Version:** v1.01 (group support added v2.9.29)

Adds exception to receive IMs from a specific avatar or group.

### @recvimfrom

```lsl
@recvimfrom:<UUID_or_group_name>=<y/n>
```

**Version:** v2.3 / v1.25 (group support added v2.9.29)

Prevents receiving IMs from a specific avatar or group.

---

**See also:** [Version Checking](version-checking.md) | [Movement](movement.md)
