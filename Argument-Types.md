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
| experience | ??? |
| team           | Accepts a string.                                            |
| tag            |                                                              |
| score          |                                                              |
| inventory | Accepts an item type parameter. Scans the entity's entire inventory. |
| mainHand | Accepts an item type parameter. |
| offHand | Accepts an item type parameter. |
| head | Accepts an item type parameter. |
| chest | Accepts an item type parameter. |
| legs | Accepts an item type parameter. |
| feet | Accepts an item type parameter. |

### Block Type Parameter

For standardization purposes, we are going to format the block in the same way as the entity selectors but we will define the properties ourselves.

| Parameters  | Description                                                  |
| ----------- | ------------------------------------------------------------ |
| id          | the [block id](https://minecraft.gamepedia.com/Java_Edition_data_values/Pre-flattening/Block_IDs) |
| state | see [block states](https://minecraft.gamepedia.com/Block_states). |

<u>Example block targets</u>

```
/maestro trigger when @BlockMine "tell @s diamonds" {tgt:{id:"diamond_block"}}
/maestro trigger when @BlockMine "tell @s darkoak" {tgt:{wood_type:"dark_oak"}}
```