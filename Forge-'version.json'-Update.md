Every time we update Forge in Almura, we must update the 'Almura - Forge Core' pack. This pack contains a file called `modpack.jar` which is essentially the universal forge jar renamed. We must add our own dependencies to this however by modifying the jar's version.json and adding the following libraries.

        {
          "name": "org.yaml:snakeyaml:1.15",
          "url": "http://repo1.maven.org/maven2/",
          "serverreq": true,
          "clientreq": true
        },        {
          "name": "ninja.leaping.configurate:configurate-core:1.1",
          "url": "https://oss.sonatype.org/content/repositories/public/",
          "serverreq": true,
          "clientreq": true
        },
        {
          "name": "ninja.leaping.configurate:configurate-yaml:1.1",
          "url": "https://oss.sonatype.org/content/repositories/public/",
          "serverreq": true,
          "clientreq": true
        },
        {
          "name": "com.flowpowered:flow-cerealization:0.1.0-SNAPSHOT",
          "url": "http://assets.inspirenxe.org/maven/",
          "serverreq": true,
          "clientreq": true
        },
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