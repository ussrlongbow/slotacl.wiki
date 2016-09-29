# Arma 3 - Playable slots access control lists (SlotACL)

This package provides functionality to individually configure access to slots in multiplayer by UIDs.

Each slot can be assigned a whitelist or blacklist (If both - blacklist ignored, whitelist is used).

## Setup

Two whitelist or blacklist people to occupy certain slots your playable slot should be given a name in editor:

1. Open your mission in editor
2. Right-click on a playable unit
3. Click on "Attributes" in drop-down list
4. Expand section "Object: Init"
5. Enter the name in "Variable Name" field

## Configuring ACL
All access configuration goes to file `longbow\slotacl\functions\fn_slotaclList.sqf`

Using this file you can whitelist or blacklist people from slot.

If you use a blacklist - all UIDs which are listed in it are restricted to occupy this slot.

**Example:**

`RWT_SLOTACL_DENY(man1) = ["123","456"];`

Users with UIDs 123 and 456 will be restricted to occupy a slot named `man1`.

White list works in an opposite direction: it allows only specified UIDs to occupy the slot.

If you create a whitelist for slot, blacklist for that slot is ignored.

Keep in mind that if empty white list is specified for slot - noone would be able to take it.

White lists and black lists are ignored for Virtual Units (Headless clients)
