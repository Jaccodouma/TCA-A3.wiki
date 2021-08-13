# Getting started
This page should explain how to get started with contributing. I'll write a basic thing but my current understanding of Arma 3 modding is basic. I mainly looked at the repositories of [CBA_A3](https://github.com/CBATeam/CBA_A3), [ACE3](https://github.com/acemod/ACE3) and [diwako_dui](https://github.com/diwako/diwako_dui) to get an idea about how to do things. 
There is also a guide by the ACE3 team on how to contribute to their mod, which helped me greatly. You can find that [here](https://ace3mod.com/wiki/development/). Do note that I've been using HEMTT (exe included) instead of mikero's tools. 

1. Clone this repository. 
1. Run `./hemtt.exe build` to compile the folders in `./addons/` into pbos. 
1. Run `./hemtt.exe file-patching` to create a link between your mod and a3 folder. 
1. Enable file patching in the Arma 3 Launcher. 
1. Load the required mods (ACE, CBA and DUI). 
1. Load your local mod (The repository folder).
1. Add the following code to the description.exe of your test mission (to disable some ACE function caching): 
```ts
class CfgSettings {
    class CBA {
        class Caching {
            compile = 0;
            xeh = 0;
            functions = 0;
        };
    };
};
```

You should now be able to change functions, reload the mission and see changes. If you add/remove files and/or change something in a config you need to relaunch the game. 

# Coding guidelines
I try to largely follow [ACE3's coding guidelines](https://ace3mod.com/wiki/development/coding-guidelines.html), with some notes: 
* I haven't bothered with a stringtable (yet). 
* I don't have an addon template. I might make one? Maybe using ACE's works?
* I've been too lazy to read the whole thing so I might miss it every now and then, feel free to point this out wherever :p 

If you are working on a new feature, create an appropriately named branch to work in, and submit a pull request when you're done. 

Try to use CBA wherever possible. [This article](https://ace3mod.com/wiki/development/arma-3-scheduler-and-our-practices.html) (by the ACE3 team again) explains some things regarding the scheduler that's also very useful. 