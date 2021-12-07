# Global Variable Setup for UNIUI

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

Then from there you can place the set setup on_action right below it as follows.

```
on_game_start = {
    on_action = {
        on_your_mod_name_here_start
    }
}
on_your_mod_name_here_start = {
    effect = {
        set_global_variable = {
	    name = Mod_is_loaded
	    value = yes
	}
    }
}
```

Perfect! Now all you'll need to do is let the UNIUI Team know what is your variable so they can prepare to integrate your mod.







### Current List of Global Vars
**For those that want to integrate mods into your own, you can use preexisting global vars to detect when another mod is loaded to change your events and decisions script accordingly.**

**Kingdom of Heaven:** `KoH_is_loaded` (uses Res Publica)

**Core Title Inheritance:** `CTI_is_loaded` (awaiting mod update)

**Submission to Authority:** `mod_StA_active`

**Prisoners of War:** `mod_PoW_loaded`

**Terms and Conditions May Apply:** `mod_TCMA_loaded`

**In My Honest Opinion:** `mod_IMHO_loaded`