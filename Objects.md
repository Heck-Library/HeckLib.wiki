# Objects
This page shows the basic usage of objects and what you can do with them.
## Basic usage
>Objects can be created using the following syntax.
>```ts
>new Note(4)
>```
>This creates a new note with a time value of 4.
>
>You can add properties to it, such as .track("trackName"). Properties are added using methods in the following way.
>```ts
>new Note(4)
>   .track("trackName")
>   .lineLayer(2)
>   .scale([6.9, 1, 1])
>```
>An object is pushed by calling the push() method. Like so.
>```ts
>new Note(4)
>   .track("trackName")
>   .lineLayer(2)
>   .scale([6.9, 1, 1])
>   .push();
>```
>This is the base syntax for all objects/events.
# Object types
>## Global object properties
>These properties are supported by both notes and walls.
>>### Supported properties
>>
>> #### Initial values
>> - `.track(string|string[])` Assigns the object's track.
>> - `.color(vec4)` Assigns the object's color.
>> - `.lineIndex(0-3)` Assigns the object's.
>> - `.pos(vec2)` Overrides the object's position.
>> - `.rot(vec3)` Assigns the object's rotation.
>> - `.localRot(vec3)` Assigns the object's localRotation.
>> - `.scale(vec3)` Assigns the object's scale.
>> - `.njs(number)` Assigns the object's NJS.
>> - `.offset(number)` Assigns the object's offset.
>> - `.fake(boolean)` Sets whether the object is fake or not.
>> - `.interactable(number)` Sets whether the object is interactable or not.
>> #### Animated values
>> - `.posAnim(vec3|vec3[])` Assigns the object's position animation.
>> - `.defPosAnim(vec3|vec3[])` Assigns the object's definitePosition animation.
>> - `.rot(vec3|vec3[])` Assigns the object's rotation animation.
>> - `.localRotAnim(vec3|vec3[])` Assigns the object's localRotation animation.
>> - `.scaleAnim(vec3|vec3[])` Assigns the object's scale animation.
>> - `.colorAnim(vec4|vec4[])` Assigns the object's color animation.
>> - `.interactableAnim(vec1|vec1[])` Assigns the object's interactable animation.
>> - `.disAnim(vec1|vec1[])` Assigns the object's dissolve animation.
>> - `.disArrAnim(vec1|vec1[])` Assigns the object's dissolveArrow animation.

>## Notes
>Notes are created with the following.
>```ts
>new Note(time)
>```
>>### Supported properties
>> - `.direction(0-8)` Assigns the note's cutDirection.
>> - `.lineLayer(0-2)` Assigns the note's lineLayer.
>> - `.lineIndex(0-2)` Assigns the note's lineIndex.
>> - `.type(0,1,3)` Assigns the note's type.
>> - `.flip(vec2)` Assigns the note's flip animation.
>> - `.disableNoteGravity(boolean)` Disables the notes's gravity animation.
>> - `.disableSpawnEffect(boolean)` Disables the notes's spawn flash effect.
>> - `.disableNoteLook(boolean)` Disables the notes's rotation relative to the player.

>## Walls
>Walls are created with the following.
>```ts
>new Wall(time)
>```
>>### Supported properties
>> - `.duration(number)` Sets the duration of the wall.