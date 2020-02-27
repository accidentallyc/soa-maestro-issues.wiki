## Trigger Parameters

Each listener to a trigger can be parameterized to an extent but all parameters are optional. Some parameters have a common type that is used across all the triggers, these parameter types are the entity type,  the block type and the item type parameters.

### Entity Type Parameter

These are most commonly used in either **src** and **tgt** parameter.

For illustration purposes look at the command below. This command will look for the nearest red-team player with atleast 100 points and tell him "you won!".

```
/maestro trigger when @EntityDeath "tell @s dead!" {src:{score:{points:100}, team:red}}
```

| **Parameters** | Description                                                  |
| -------------- | ------------------------------------------------------------ |
| type           | Accepts an entity type. For examples of this argument see [summon command](https://minecraft.gamepedia.com/Commands/summon). |
| health | Accepts an integer. |
| level | Accepts an integer. |
| team           | Accepts a string.                                            |
| tag            | Accepts a string. |
| score          | Accepts a map of Integers. Example `..., score:{deaths:..2, points:5}`                         |
| inventory | Accepts an item type parameter. Scans the entity's entire inventory |
| mainHand | Accepts an item type parameter. |
| offHand | Accepts an item type parameter. |
| helmet | Accepts an item type parameter. |
| chestplate | Accepts an item type parameter. |
| leggings | Accepts an item type parameter. |
| boots | Accepts an item type parameter. |

### Block Type Parameter

| Parameters  | Description                                                  |
| ----------- | ------------------------------------------------------------ |
| id          | the [block id](https://minecraft.gamepedia.com/Java_Edition_data_values/Pre-flattening/Block_IDs) |
| state | see [block states](https://minecraft.gamepedia.com/Block_states). |

### Item Type Parameter

| Parameters  | Description                                                  |
| ----------- | ------------------------------------------------------------ |
| id          | Accepts [item id](https://minecraft.gamepedia.com/Java_Edition_data_values) |
| count | Accepts an integer |
| name | Accepts a string. Ignore text components like color |

```
/maestro trigger when @BlockMine "tell @s diamonds" {tgt:{id:"diamond_block"}}
/maestro trigger when @BlockMine "tell @s darkoak" {tgt:{wood_type:"dark_oak"}}
```