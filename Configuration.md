Configuring sInterface is different from most other addons; it's all done out of game using lua files.

Out of game configuration means we can ignore the `WTF/` directory—this is where Warcraft saves your settings. If you want to move your UI to another PC, just take the `Interface` directory with you and you're good to go. 

There's also no need to spend any time finding your mains AddOn profile when creating an alt.

## Enable User Configuration

1. Locate your `sInterface` install inside `Interface/AddOns/`
1. Open the `config.user` directory
1. Remove the leading prefix from `_config.user.lua`
1. If you were in game, you'll need to restart just this one time

## Configuration
To override the default configuration, add entries to the `config.user.lua` file. 

For example, the default auras configuration looks something like

```lua
C["auras"] = {                                                                                                                                                                                                                             
        enabled = true,                                                                                                                                                                                                                    
        durationHeight = 12,                                                                                                                                                                                                               
        size = 26,                                                                                                                                                                                                                         
        spacing = -8,                                                                                                                                                                                                                      
        max_per_row = 8                                                                                                                                                                                                                    
}
```

If you wanted to change how many auras appear on each row to 12, you'd add the following to `config.user.lua`

```lua
U_C["auras"] = {
        max_per_row = 12
}
```

## Apply your configuration

`/rl` or `/reload` in game to reload your UI