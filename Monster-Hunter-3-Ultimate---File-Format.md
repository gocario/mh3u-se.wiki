Welcome to the mh3u-se file format wiki!

### Save

| Offset (hex) | Size (byte) | Description |
| ------------ | ----------- | ----------- |
| 0x4          | 1           | Sex         |
| 0x5          | 1           | Face        |
| 0x6          | 1           | Hair        |
| 0x7          | 10          | Name        |
| 0x24         | 4           | Money       |
| 0x28         | 2           | Skin        |
| 0xab         | 1           | Voice       |
| 0xac         | 96          | Inventory   |
| 0x10c        | 128         | Pouch       |
| 0x18c        | 4000        | Chest       |
| 0x112c       | 8000        | Box         |


## Item

| Offset | Size | Description |
| ------ | ---- | ----------- |
| 0x0    | 2    | Identifier  |
| 0x2    | 2    | Count       |


## Inventory

Swordsman inventory

| Offset | Size | Description |
| ------ | ---- | ----------- |
| 0x0    | 4    | Item 1      |
| 0x4    | 4    | Item 2      |
| ...    | ...  | ...         |
| 0x5c   | 4    | Item 24     |


## Pouch

Gunner pouch

| Offset | Size | Description |
| ------ | ---- | ----------- |
| 0x0    | 4    | Item 1      |
| 0x4    | 4    | Item 2      |
| ...    | ...  | ...         |
| 0x7c   | 4    | Item 32     |


## Chest

Item chest

| Offset | Size | Description |
| ------ | ---- | ----------- |
| 0x0    | 4    | Item 1      |
| 0x4    | 4    | Item 2      |
| ...    | ...  | ...         |
| 0xf9c  | 4    | Item 1000   |


## Box

Equipment box

| Offset | Size | Description    |
| ------ | ---- | -------------- |
| 0x0    | 8    | Equipment 1    |
| 0x8    | 8    | Equipment 2    |
| ...    | ...  | ...            |
| 0x1f38 | 8    | Equipment 1000 |



## Equipment

| Offset | Size | Description    |
| ------ | ---- | -------------- |
| 0x0    | 1    | Equipment type |
| 0x1    | 1    | *foo12*        |
| 0x2    | 2    | Identifier     |
| 0x4    | 2    | *foo3*         |
| 0x6    | 2    | *foo4*         |
| 0x8    | 2    | First Jewel's identifier  |
| 0xa    | 2    | Second Jewel's identifier |
| 0xc    | 2    | Third Jewel's identifier  |
| 0xe    | 2    | *foo8*         |

## Armor

| Offset | Size | Description    |
| ------ | ---- | -------------- |
| 0x0    | 1    | Equipment type |
| 0x1    | 1    | Upgrade level  |
| 0x2    | 2    | Identifier     |
| 0x4    | 1    | *foo31*        |
| 0x5    | 1    | Blue C-Comp.   |
| 0x6    | 1    | Green C-Comp.  |
| 0x7    | 1    | Red C-Comp.    |
| 0x8    | 2    | First Jewel's identifier  |
| 0xa    | 2    | Second Jewel's identifier |
| 0xc    | 2    | Third Jewel's identifier  |
| 0xe    | 2    | *foo8*         |

## Charm

| Offset | Size | Description    |
| ------ | ---- | -------------- |
| 0x0    | 1    | Equipment type |
| 0x1    | 1    | Slots Count    |
| 0x2    | 2    | Identifier     |
| 0x4    | 1    | First Skill's identifier  |
| 0x5    | 1    | First Skill's value       |
| 0x6    | 1    | Second Skill's identifier |
| 0x7    | 1    | Second Skill's value      |
| 0x8    | 2    | First Jewel's identifier  |
| 0xa    | 2    | Second Jewel's identifier |
| 0xc    | 2    | Third Jewel's identifier  |
| 0xe    | 2    | *foo8*         |

## Weapon

| Offset | Size | Description    |
| ------ | ---- | -------------- |
| 0x0    | 1    | Equipment type |
| 0x1    | 1    | Upgrade level  |
| 0x2    | 2    | Identifier     |
| 0x4    | 1    | *foo31*        |
| 0x5    | 1    | Blue Color     |
| 0x6    | 1    | Green Color    |
| 0x7    | 1    | Red Color      |
| 0x8    | 2    | First Jewel's identifier  |
| 0xa    | 2    | Second Jewel's identifier |
| 0xc    | 2    | Third Jewel's identifier  |
| 0xe    | 2    | *foo8*         |