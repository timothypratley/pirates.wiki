This article describes the combat system.

# Guns
Basic cannons deal 5 damage.  To fire your first/bow gun, press the GUN1 key (8 by default).  To fire successfully the gun must be crewed, and then loaded, fired, and then cleaned.  Once a gun is crewed, it does not need to be crewed again.  Times are defined as follows:

| Action | Base time | Description |
|------|------|------|
| Crew | 2500ms | Required for an uncrewed gun to fire, occurs before the gun fires |
| Load | 1000ms | Required for a crewed gun to fire, occurs before the gun fires |

Gun statuses are represented graphically in game  Consider the following examples:

## Frigate example

Newly spawned frigate equipped with 6 guns

| 1 | 2 | 3 | 4 | 5 | 6 |
|------|------|------|------|------|------|
| A | A | A | A | A | A |
| 0ms | 0ms| 0ms| 0ms| 0ms| 0ms|

Frigates have 4 gun crew, so the captain fires fires AFT(1), BOW(2), and PORT(3,4)(broadside, 2 guns) all simultaneously

| 1 | 2 | 3 | 4 | 5 | 6 |
|------|------|------|------|------|------|
| F! | F! | F! | F! | U | U |

BOOM(1)/BOOM(2)/BOOMBOOM(3,4)

| 1 | 2 | 3 | 4 | 5 | 6 |
|------|------|------|------|------|------|
| R | R | R | R | U | U |
| 1000ms | 1000ms| 1000ms| 1000ms| 2500ms| 2500ms|

The captain sees danger on the starboard and wants to fire again.  The following fire option is available in 1000ms

| 1 | 2 | 3 | 4 | 5 | 6 |
|------|------|------|------|------|------|
| A | A | A | A | U | U |
| 0ms | 0ms| 0ms| 0ms| 1500ms| 1500ms|

The captain fires AFT(1) and BOW(2)

| 1 | 2 | 3 | 4 | 5 | 6 |
|------|------|------|------|------|------|
| F! | F! | A | A | U | U |
| 0ms | 0ms| 0ms| 0ms| 1500ms| 1500ms|

The starboard broadside is available in 1500ms

| 1 | 2 | 3 | 4 | 5 | 6 |
|------|------|------|------|------|------|
| A | A | U | U | F! | F! |
| 0ms | 0ms| 2500ms| 2500ms| 1500ms| 1500ms|

+1000ms

AFT(1), BOW(2)  BOOM/BOOM (2 simultaneous booms)

+1500ms 

PORT(5,6)  BOOMBOOM 


# Abilities
Abilities can be used to turn the tide of battle, and typically have the following target types and ranges

## Target

| Target | Description |
|------|-------|
| None | This ability does not target anything.  Read the ability text for details . |
| Self | This ability is centered on your ship.  Combine this with the range for details of what this ability effects |
| Ship | This ability targets any ship, including your self.  Check the range to ensure it is a valid target |
| Other | This ability targets another ship, NOT including your self.  Check the range to ensure it is a valid target |

## Range

| Range | Description |
|------|------|
| None | This ability does not have a specific range  Read the ability text for details |
| Boarding | This ability is only effective when the target is within half a ship length of the activating captain's ship
| Gun | This ability is only effective when the target is within gun range of the activating captain's ship |
| Lookout | This ability is only effect when the target is within lookout range (on the same screen) of the activating captain's ship |
| Map | This ability is only effective when the target is within the same map of the activating captain's ship


The core mechanic is shooting 
Entry level ship is fast and small, maneuvrable and can go really close to land, it has 1 deck gun, aiming straight forward.  To fire press space

and you will hit whatever is in front of you

Aa your ship gets bigger you get more hull points and guns and are heaps less maneuverable and a fair bit slower

So in fully decked out frigate you have broadsides and poop canon and deck canon

Everyone has abilities

Big frigate can't go too close to land

So to fight I would be:

Moving right hand between say M (deck canon) Comma (starboard broadside) Full Stop (poop gun) Slash (port broadside)

Moving left hand wsad to jockey for position and control speed

There is a finate range.  You shoot the Canon people in the way get hit.