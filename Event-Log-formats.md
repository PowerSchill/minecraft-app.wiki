# Block Events



```JSON
{
    /* Standard fields common to ALL events. */
    "game_time": "84576742",
    "minecraft_server": "SplunkCraft",
    "world": "overworld",
    "dest": {
      "x": "86",
      "y": "66",
      "z": "154"
    },
    "category": "block",
    "action": "break",
    /* Standard fields common to all BLOCK events. */
    "block": {
        "base_type": "LOG",
        "item": "OAK_LOG"
    },
    /* Fields specific to break action .*/
    "player": "Meson3902",
    "tool": {
      "enchants": [
        {
          "enchant": "silktouch",
          "level": "3"
        }
      ],
      "item": "DIAMOND_AXE"
    },
}`