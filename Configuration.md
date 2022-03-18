# Table of contents

* [Rewards](#Rewards) 
* [Sounds](#Sounds) 
* [Storage](#Storage) 

## Rewards

```yaml
rewards:
  # reward name, available under %name% placeholder
- name: "Advanced"
  # should command be pick randomly from command list below?
  random: true
  # is permission to claim this reward required?
  permission: true
  # message to be sent to player when claim reward
  message: "&aRewards&f: You claimed the &7%name%&f daily reward!"
  # global message when player claim reward
  broadcast-message: ""
  # command list to be executed when claim reward
  commands:
  - "give %player minecraft:diamond 1;say %player earned a common diamond"
  - "give %player minecraft:emerald 1;say %player earned a rare emerald"
```

## Sounds

When enabled, player will hear this sound if claim reward.

```yaml
claim-sound:
  enabled: true
  type: "ENTITY_PLAYER_LEVELUP"
  volume: 1.0
  pitch: 1.0
```

When enabled, player will hear this sound if have already claimed reward and have to wait.

```yaml
no-reward-sound:
  enabled: true
  type: "BLOCK_ANVIL_LAND"
  volume: 1.0
  pitch: 1.0
```

## Storage

If set to true, any data will be assigned to the player's IP address instead of the account.

```yaml
save-to-ip: false
```

Defines where the data will be stored, `“flat”` = in file, `“mysql”` = in mysql database.

```yaml
data: "flat"
```