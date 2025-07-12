# About

"Fluffy Fur" - a mod library by MaxBogomol.  
When I was developing Wizard's Reborn, all the renders code were inside the mod, but then I realized that I wanted to create other mods.  
So, I took all the features from Wizard's Reborn and moved them to my library called Fluffy Fur, greatly improving everything and adding a lot of new things.  
It's very furry.  

If you want to use my library in your mod, you should know that you should have at least some experience in modding.  
And remember, the library should not and does not do everything for you. It is just a tool to simplify.  

# Setup Guide

```properties
gradle.properties:
minecraft_version = version here
fluffy_fur_version = version here
```

#### Installation Stable

Recommended installation option.

```groovy
// Modrinth way
repositories {
  maven {
       name = "Modrinth"
       url = "https://api.modrinth.com/maven"
   }
}

dependencies {
   // your code here...
   implementation fg.deobf("maven.modrinth:fluffy-fur:${minecraft_version}-${fluffy_fur_version}")
}
 
// CurseForge way
repositories {
   maven { url "https://cursemaven.com"}
}

dependencies {
   // your code here...
   implementation fg.deobf("curse.maven:fluffy-fur-1097456:${fluffy_fur_version}") // <-- version from CurseForge here
}
```

#### Installation Dev

I use this option when developing mods to quickly change the code.  
Not recommended.

Duplicate the project, run it in IDE and publish to local maven using
_Running:_ `gradlew publishToMavenLocal`
```groovy

repositories {
   mavenLocal();
}

dependencies {
   // your code here...
   implementation fg.deobf("mod.maxbogomol.fluffy_fur:fluffy_fur:${minecraft_version}-${fluffy_fur_version}")
}
```

### Mixins

Fluffy Fur uses mixins, and without the appropriate plugin in your project, the game will not start.  

```groovy
buildscript {
    repositories {
        maven { url = 'https://files.minecraftforge.net/maven' }
        maven { url = 'https://repo.spongepowered.org/repository/maven-public/' }
        mavenCentral()
    }
    dependencies {
        classpath group: 'net.minecraftforge.gradle', name: 'ForgeGradle', version: '6.0.+', changing: true
        classpath group: 'org.spongepowered', name: 'mixingradle', version: '0.7-SNAPSHOT'
    }
}

plugins {
    id 'eclipse'
    id 'maven-publish'
    id 'net.minecraftforge.gradle' version '[6.0,6.2)'
    id 'org.spongepowered.mixin' version '[0.7,0.8)'
}
```

For more info, consult the [Mixin wiki](https://github.com/SpongePowered/Mixin/wiki/Mixins-on-Minecraft-Forge).

# Features

- [Particles](https://github.com/MaxBogomol/FluffyFur/wiki/Particles)
- Renders
- Shaders
- Player Skins
- Item Skins
- Custom menu
- Creative sub-tabs
- Built-in resource & data packs
- Modded book
- Easy networking
- Screenshake
- Raycast
- Item particles
- Item animations
- Item Models
- Attribute modifiers
- Music modifiers
- Loot modifiers
- Custom languages
- Custom splashes
- Custom fonts

- [Meow :3](https://github.com/MaxBogomol/FluffyFur/wiki/Meow-:3)
