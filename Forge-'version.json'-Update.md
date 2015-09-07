Every time we update Forge in Almura, we must update the 'Almura - Forge Core' pack. This pack contains a file called `modpack.jar` which is essentially the universal forge jar renamed. We must add our own dependencies to this however by modifying the jar's version.json and adding the following libraries.
```json
    {
      "name": "net.minecraftforge.srg2source:Srg2Source:3.2-SNAPSHOT",
      "url": "http://assets.inspirenxe.org/maven/",
      "serverreq": true,
      "clientreq": true
    },
    {
      "name": "org.spongepowered:mixin:0.1-SNAPSHOT",
      "url": "http://assets.inspirenxe.org/maven/",
      "serverreq": true,
      "clientreq": true
    },
```

On top of this, you will need to replace the entire launchwrapper block with the following.

```json
    {
      "name": "net.minecraft:launchwrapper-almura:1.2",
      "url": "http://assets.inspirenxe.org/maven/",
      "serverreq": true
    },
```