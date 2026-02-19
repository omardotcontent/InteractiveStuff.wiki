THIS IS AN OUTDATED WIKI A NEW ONE WILL BE IN PROGRESS
## InteractiveStuff Wiki & FAQ
Some Questions answered here and Info
This mod adds fun little interactive behaviors to certain items and blocks while you're holding them. It’s all about giving your first-person gameplay that extra bit of immersion and personality.  
(And yes — **1st person is absolutely recommended**.)

### FAQ
**Why when i make my own Config in Interactive Hits it doesn't work?**
- It requires a restart when you apply them!

**Will there be a backport for older versions?**
- Currently it's not planned, until the full release i might have optimized the code to make it easier to backport by then.

**Why did u make this mod?**
- Because it's what i wanted minecraft to have to complete the immersion :D

### Resource Pack Support
<img width="351" height="459" alt="template image" src="https://github.com/user-attachments/assets/32b0b8b4-2bf5-4e81-a216-224ed16c393f" />


Preview Image of the files required to support it!

A Sculk Sensor Template
```json
{
  "model": {
    "type": "minecraft:select",
    "property": "minecraft:component",
    "component": "interactivestuff:calibrated_vibrating",
    "cases": [
      {
        "when": true,
        "model": {
          "type": "minecraft:model",
          "model": "minecraft:block/calibrated_sculk_sensor_active"
        }
      }
    ],
    "fallback": {
      "type": "minecraft:model",
      "model": "minecraft:block/calibrated_sculk_sensor_inactive"
    }
  }
}
```
You can check the other JSON files how they work here and the mod handles the component to make it either true or false!
[Resource Package](https://github.com/omardotcontent/InteractiveStuff/tree/master/src/main/resources)

in InteractiveStuff for the torches to work (Redstone torch and custom torch off texture)

### Supported Mods
- Mod Menu
- YACL
- Locomotion

### Requirements
- **Only Requires Fabric API**

### Compatibility
- You won't have problems with using other mods and resourcepacks except the torch off texture is made inside the mod so either some resource packs have it or no xD (you can really just take the torch texture and make the top burnt out)

### About "Hold My Items" & Locomotion
-> Currently waiting for 5.1 to get released and give it a try
-> Locomotion is supported but it might bug out in future locomotion's updates bec it's still in it's early stages.

### How does the version numbering works
0.5.5 for example
1st one stands for generation -> if i decided to remake it and etc
2nd one stands for drops -> it was a mistake starting with 5 at 1st but now it will make more sense from now on.
3rd one stands for hotfixes or QOL Changes 
**These version numbers will be applied after 0.5.5
(Before it was just random numbering :skull: )**


### Version Supports
Currently it supports 1.21.10+