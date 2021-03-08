# scripts.yml explanation

In the scripts.yml file all scripts are defined.

Every script contains a unique name and the actions, that are called within this script. The example script is called _rewardChest_ and determines the lasz location of a player, sets the material under this location and then adds items to this block.

`scripts:
- ==: ScriptEntity
  name: rewardChest
  actions:
  - ==: RestActionStub
    context: PLAYER
    action: getLastLocation
  - ==: RestActionStub
    context: WORLD
    action: setMaterial
  - ==: RestActionStub
    context: WORLD
    action: addToContainer`