## Triggers

Before using these triggers, make sure you read the [Argument-Types](Argument-Types) page.

### BlockRightClick

When a player right clicks a block. This also fires when placing down a block.

| Parameters | Data Type   | Description                       |
| ---------- | ----------- | --------------------------------- |
| src        | Entity Type | Player performing the right click |
| tgt        | Block Type  | Block being clicked               |

### BlockLeftClick

| Parameters | Data Type   | Description                      |
| ---------- | ----------- | -------------------------------- |
| src        | Entity Type | Player performing the left click |
| tgt        | Block Type  | Block being clicked              |

### EntityAttack

| Parameters | Data Type   | Description                  |
| ---------- | ----------- | ---------------------------- |
| src        | Entity Type | Entity performing the attack |
| tgt        | Entity Type | Entity that is being hurt    |

### EntityHurt

This is the reverse of the EntityAttack. The src and tgt here are swapped.

| Parameters | Data Type   | Description                  |
| ---------- | ----------- | ---------------------------- |
| src        | Entity Type | Entity performing the attack |
| tgt        | Entity Type | Entity that is being hurt    |

### EntityKill

| Parameters | Data Type   | Description                |
| ---------- | ----------- | -------------------------- |
| src        | Entity Type | Entity performing the kill |
| tgt        | Entity Type | Entity that was killed     |

### EntityDeath

This is the reverse of the EntityKill. The src and tgt here are swapped.

| Parameters | Data Type   | Description                |
| ---------- | ----------- | -------------------------- |
| src        | Entity Type | Entity that was killed     |
| tgt        | Entity Type | Entity performing the kill |

### PlayerRespawn

| Parameters | Data Type   | Description          |
| ---------- | ----------- | -------------------- |
| src        | Entity Type | Player being respawned|

### Custom

See [custom triggers](Custom-Triggers).

| Parameters | Data Type   | Description          |
| ---------- | ----------- | -------------------- |
| src        | Entity Type | Player executing the trigger |
| name       | String | Name of the custom trigger |