## Direct Transfers ##
Drag an item from one avatar's A0 inventory into another avatar A1. Have a third avatar A2 in the scene.
### Item: Wearable ###
### Item: Script ###

### Item Single object ###
#### Box C ####
* Assert: Shown permissions of object in A1's inventory are just C, i.e. (no modify)(notransfer)
* Assert: A1 can rez object inworld and keep it in inventory too
* Assert: Shown permissions of object for A1 are "you cannot modify this object"
* Assert: A1 can take a copy of object into inventory
* Assert: Shown permissions of copy in A1'a inventory as just C
* Assert: A1 can rez the taken copy in world
* Assert: The new copy inworld is also only C "You cannot modify this object"
* Assert: A1 can duplicate object inworld
* Assert: A1 cannot give the object or its copy to A0 or A2
* Assert: A0 and A2 cannot take the object
#### Box CT ####
#### Box MC ####
#### Box MCT ####
#### Box MT ####
#### Box T ####

### Item: Multi-part object ###
### Item: Container object ###