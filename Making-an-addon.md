_**The current version is 1.12.1-0.2.1.3**_

To get Tinkers Complement into your dev environment you need to add it as a dependency.

First you need to add our maven repo to your **build.gradle**:

    repositories {
        ...
        maven {
            name 'DVS1 Maven FS'
            url 'http://dvs1.progwml6.com/files/maven'
        }
    }

Then you need to tell it to get Tinkers Complement from there:

    dependencies {
        deobfCompile "slimeknights.mantle:Mantle:1.12-<mantle_build>"
        deobfCompile "slimeknights:TConstruct:1.12-<tic_build>"
        deobfCompile "knightminer.tcomplement:TinkersComplement:1.12.1-<tcomp_build>"
    }

Mantle and Tinkers Construct are needed for Tinkers Complement, you can that build info [here](https://github.com/KnightMiner/TinkersComplement/blob/master/build.properties#L8-L9) in Tinkers Complement's build info.