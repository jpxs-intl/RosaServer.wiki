# Item
Represents an item in the game.

## Item Types 

Use the command `listitemtypes` in the console to see a full updated list in case of Sub Rosa updates.
Can also be accessed with `enum.item.[item name]`

ID | Name
--- | ---
0 | Auto 5
1 | AK-47
2 | AK-47 Magazine
3 | M-16
4 | M-16 Magazine
5 | Magnum
6 | .45 Bullets
7 | MP5
8 | MP5 Magazine
9 | Uzi
10 | Uzi Magazine
11 | 9mm
12 | 9mm Magazine
13 | Grenade
14 | Bandage
15 | Briefcase
16 | Open Briefcase
17 | Cash (Round)
18 | Cash (World)
19 | Black Disk
20 | Green Disk
21 | Blue Disk
22 | White Disk
23 | Gold Disk
24 | Red Disk
25 | Cell Phone
26 | Walkie Talkie
27 | Key
28 | Door
29 | Newspaper (World spawn paper)
30 | Burger
31 | Desk (Broken)
32 | Lamp (Broken)
33 | Pay Phone (.25 Phone)
34 | Memo (Blank sheet of paper)
35 | Soccer Ball
36 | Rope
37 | Box
38 | Big Box (Plank)
39 | Computer
40 | Arcade
41 | Table
42 | tabletest2 (Table, no physics)
43 | cubewall (White wall)
44 | Bottle
45 | Watermelon

## Fields

```
🔒 - This value is Read-Only and cannot be set.
💾 - You need to call item:update() after changing this value for it to be networked to the client.
❓ - This field is optional, and can be nil.
❗ - This field only exists for certain item types, see the field description for more information.
```

Info | Field | Type | Description
--- | --- | --- | ---
🔒| class | string | `"Item"`
. | data | table | A table that can be used to store data on the item. See [Data](/misc/Data.md) for more information.
. | type | [ItemType](#/types/ItemType.md) | The type of the item.
. | despawnTime | integer | Ticks remaining until removal.
. | parentSlot | integer |  The slot this item occupies if it has a parent.
❓| parentHuman | [Human](#/types/Human.md) | The human this item is mounted to, if any.
❓| parentItem | [Item](#/types/Item.md) | The item this item is mounted to, if any.
. | pos | [Vector](#/types/Vector.md) | Position.
. | vel | [Vector](#/types/Vector.md) | Velocity.
. | rot | [RotMatrix](#/types/RotMatrix.md) | Rotation.
. | bullets | integer | How many bullets are inside this item.
. | numChildItems | integer | How many child/sub-items are linked to this item.
❗| memoText | string | Only valid if item type is a Memo (`34`); holds the 1024 character memo string.
. | cooldown | integer | 
. | cashSpread | integer | 
. | cashAmount | integer | 
. | cashPureValue | integer | 
❗| computerCurrentLine | integer | Only valid if item type is a Computer (`39`); The current line of text being typed.
❗| computerTopLine | integer | Which line is at the top of the screen.
❗| computerCursor | integer | The location of the cursor, -1 for no cursor.
🔒| index | integer | The index of the array in memory this is (0-1023).
. | isActive | boolean | Whether or not this exists, this can only be changed in certain phases of the tick.Ony change if you know what you're doing.
. | hasPhysics | boolean | Whether this item is currently physically simulated.
. | physicsSettled | boolean | Whether this item is settled by gravity.
. | physicsSettledTimer | integer | How many ticks the item has been settling. Once it has reached 60, it will be settled.
. | isStatic | boolean | Whether the item is immovable.
. | isInPocket | boolean | Whether the item is being held in hand or in inventory.
. | rigidBody | [RigidBody](#/types/RigidBody.md) | The rigid body representing the physics of this item.
❓❗| vehicle | [Vehicle](#/types/Vehicle.md) | Only valid if item type is a Key (`27`); The vehicle which this item is a key for.
❓❗| grenadePrimer | [Player](#/types/Player.md) | Only valid if item type is a Grenade (`13`); The player who primed this grenade.
💾❗| phoneTexture | integer | Only valid if item type is a Cell Phone (`25`); The phone's texture ID. 0 for white, 1 for black.
❗| phoneNumber | integer | Only valid if item type is a Cell Phone (`25`); The number used to call this phone.
❗| callerRingTimer | integer | Only valid if item type is a Cell Phone (`25`); Elapsed ticks since began ringing another phone. Value between 0 and 768.
💾❗| phoneStatus | integer | Only valid if item type is a Cell Phone (`25`); The status of the phone. 0 for idle, 1 for phone book, 2 for calling/ringing, 3 for call in progress, 4 for busy tone, 5 for out of service
💾❗| displayPhoneNumber | integer | Only valid if item type is a Cell Phone (`25`); The number currently displayed on the phone.
❗| enteredPhoneNumber | integer | Only valid if item type is a Cell Phone (`25`);  The number that has been entered on the phone. Will reset upon reaching 4 digits.
❓❗| connectedPhone | [Item](#/types/Item.md) | Only valid if item type is a Cell Phone (`25`); The phone that this phone is connected to.

## Methods

### item:remove()
Removes the item from the game.

```lua
    local item = items.create(itemTypes[enum.item.box], Vector(), orientations.n)
    item:remove()

    print(item.isActive) -- false
```

### item:update()

Updates the item's networked values.
returns the created [Event](#/types/Event.md)

```lua
    local item = items.create(itemTypes[enum.item.phone], Vector(), orientations.n)
    item.phoneTexture = 1
    item:update()
```

### item:mountItem(childItem, Slot)
Mounts a child item to this item.

```lua
    local item = items.create(itemTypes[enum.item.m16], Vector(), orientations.n)
    local childItem = items.create(itemTypes[enum.item.m16_mag], Vector(), orientations.n)
    item:mountItem(childItem, 0)
```

### item:unmount()
Unmounts this item from its parent.

```lua
    local item = items.create(itemTypes[enum.item.m16_mag], Vector(), orientations.n)
    local childItem = items.create(itemTypes[enum.item.m16_mag], Vector(), orientations.n)
    item:mountItem(childItem, 0)

    -- later

    childItem:unmount()
    print(childItem.parentItem) -- nil
```

### item:speak(message, volumeLevel)
Speak a message from the item.
The item does not need to be a phone or a walkie talkie for this to work.

```lua
    local item = items.create(itemTypes[enum.item.phone], Vector(), orientations.n)
    item:speak("Hello, world!", 1) -- 0 = whisper, 1 = normal, 2 = yell.
```

### item:explode()
Explode like a grenade, whether or not it is one.
Does not alter or remove the item.

```lua
    local item = items.create(itemTypes[enum.item.grenade], Vector(), orientations.n)
    item:explode()
```