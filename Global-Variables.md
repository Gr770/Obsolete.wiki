Global Startup Variables are _required_ for UNIUI to detect when your mod is loaded. 

Thankfully this is the easiest thing to add to your mod for compatibility. Let's go through it.

First you'll want to set up an on_action file in your common/on_action folder with a custom file name. Be sure to make it UTF-8 BOM.

![](https://i.imgur.com/rDxFZiB.png)

Inside the on_actions you want to set up an on_Action for game start

```
on_game_start = {
    on_action = {
        on_your_mod_name_here_start
    }
}
```